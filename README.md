# NAME

Perl::Critic::Policy::InputOutput::RequireCheckedIOOpen - Check what IO::File->new and the other IO::\* openers return.

# VERSION

version 0.001

# SYNOPSIS

```perl
my ( $path, $dir );

my $log = IO::File->new( $path, 'r' );                 # reported
my $in  = IO::File->new( $path, 'r' ) or die "$path: $!";

my $dh = IO::Dir->new($dir);
die "$dir: $!" unless $dh;                             # checked
```

# DESCRIPTION

`InputOutput::RequireCheckedOpen` reports an `open` whose result nobody
checks.  The core IO::\* modules open a file, a directory or a socket in a
constructor or in a method, and return undef when that fails, with the reason in
`$!`.  This policy reports such a call whose result nobody checks.  An
unchecked handle fails later, at its first read or write, far from the cause,
and without the reason.

## Which calls

A constructor of an IO::\* class: `new` with arguments, `new_tmpfile` and
`new_from_fd`, called on the class by name, as `IO::File->new(...)`.
`new` with no arguments makes a handle that is not open yet, and cannot fail.

A method that opens a handle that already exists: `open` and `fdopen`,
called on one of those classes by name, or on a scalar that this scope set
from one of their constructors, as in

```perl
my $fh = IO::File->new;
$fh->open( $path, 'r' );
```

The variable is set by the last statement before the call, in its block or a
block around it, that declares it or assigns to it.  A method of these names on
anything else, such as `$self->{fh}->open(...)`, an argument of the sub,
or `$browser->open($url)`, is left alone, because its class is not known
here.

["CONFIGURATION"](#configuration) changes all three lists.

## Checked

The result is checked when it is tested where it is made: followed by `or`,
`||`, `//`, `and`, `&&`, `xor` or `?`, or in the condition of an `if`,
an `unless`, a loop or a postfix modifier.  That holds through parentheses
and through an assignment, so `( my $fh = IO::File->new(...) ) or die` is
checked.

It is also checked when it is assigned, and the next statement tests the
variable that it was assigned to: in the condition of an `if` or `unless`, in
a postfix `if` or `unless`, or before one of the operators above, as in
`$fh or die` and `defined $fh or die`.  Only the next statement counts.

## Passed on

Some results go to code that this policy does not read, which checks them or
does not.  It leaves them alone: a result that is returned, an argument of a
sub or a method, or the last statement of a sub or a `map` block.  The last
statement of a `do` or an `eval` block passes its value to the block, and the
block is then read as the call was, so `do { IO::File->new(...) } or die`
is checked.  ["passes\_value\_on" in Perl::Critic::Distribution::PPI](https://metacpan.org/pod/Perl%3A%3ACritic%3A%3ADistribution%3A%3APPI#passes_value_on) decides which
statement passes its value on, for this policy and for
[Perl::Critic::Policy::ErrorHandling::RequireCheckedIndirectResults](https://metacpan.org/pod/Perl%3A%3ACritic%3A%3APolicy%3A%3AErrorHandling%3A%3ARequireCheckedIndirectResults).

## Not checked

A result that is dropped, or assigned and not tested in the next statement, or
stored in an array or a hash, by `push`, `unshift` or `splice` or in a
constructor such as `{ fh => IO::File->new(...) }`, or used by another
operator, as in `IO::File->new(...)->getline`.

# CONFIGURATION

```
[InputOutput::RequireCheckedIOOpen]
classes      = IO::File IO::Dir My::Handle
constructors = new new_tmpfile
methods      = open fdopen reopen
```

Each replaces the default list, which ["Which calls"](#which-calls) gives.  The default of
`classes` is IO::File, IO::Dir, IO::Handle, IO::Pipe, IO::Socket,
IO::Socket::INET, IO::Socket::UNIX and IO::Socket::IP.

## METHODS

### supported\_parameters

`classes`, `constructors` and `methods`.  See ["CONFIGURATION"](#configuration).

Returns a list of three HashRefs, the description of each parameter that
Perl::Critic reads.

```perl
my @parameters = $policy->supported_parameters;
```

### default\_severity

Highest: a handle that did not open fails later, far from the cause.

Returns Int, the `$SEVERITY_HIGHEST` of [Perl::Critic::Utils](https://metacpan.org/pod/Perl%3A%3ACritic%3A%3AUtils).

```perl
my $severity = $policy->default_severity;
```

### default\_themes

`bugs` and `maintenance`.

Returns a list of strings, the names of the themes.

```perl
my @themes = $policy->default_themes;
```

### applies\_to

The name of the method, which is where a call of a constructor or of an opener
can be told from any other call.

Returns Str, the class of PPI element.

```perl
my $class = $policy->applies_to;
```

### violates

One violation for each call that opens a handle and whose result nobody
checks, as ["Which calls"](#which-calls) and ["Checked"](#checked) say.

Returns a list of Perl::Critic::Violation objects: one when the word is the
method of such a call, and none otherwise.

```perl
my @violations = $policy->violates($word);
```

### opener\_at

```perl
my ( $first, $last, $name ) = $policy->opener_at($word);
```

Whether a word is the method of a call that opens a handle, as
["Which calls"](#which-calls) says.

Returns a list of two PPI::Element objects and a string: the first and the
last element of the call, which are siblings in one statement, and the name of
the call for the report, such as `IO::File->new` or `->open`.
Returns nothing when the word is not the method of such a call.

### is\_constructed

```perl
my $known = $policy->is_constructed( '$fh', $elem );
```

Whether a scalar is set from a constructor of one of the classes, as seen
from an element: the last statement before it that declares the variable or
assigns to it, as ["statements\_before"](#statements_before) finds them, assigns the result of
`CLASS->CONSTRUCTOR`.

Returns 1 when it does, and 0 otherwise.

## FUNCTIONS

The steps of `violates`, for its tests.

### is\_checked

```perl
my $checked = is_checked( $first, $last );
```

Whether the value of the elements from `$first` to `$last`, siblings in one
statement, is checked or passed on, as ["Checked"](#checked) and ["Passed on"](#passed-on) say.  It
reads outward from the call, through parentheses, an assignment, and the `do`
or `eval` block that the call is the last statement of.

Returns 1 when the value is checked or passed on, and 0 otherwise.

### statements\_before

```perl
my @statements = statements_before($elem);
```

The statements that run before an element in its scope, nearest first: the
statements that hold it, the statements before each of them in its block, and
the statements of a condition before a block, as in `if ( my $fh = ... ) { }`.
The statements inside an earlier statement, such as the body of a sub, are not
among them.

Returns a list of PPI::Statement objects, nearest first, which is empty when
no statement runs before the element.

### assignment\_to

```perl
my $value = assignment_to( $statement, '$fh' );
```

What a statement assigns to a scalar.

Returns ArrayRef, the significant elements after the `=` of `my $fh = ...`
or `$fh = ...`.  The array is empty for a declaration with no such `=`, as
`my ( $fh ) = @_`.  Returns undef when the statement neither declares the
variable nor assigns to it.

### tests\_variable

```perl
my $tests = tests_variable( $statement, canonical(@lhs) );
```

Whether a statement tests a variable, as ["Checked"](#checked) says: in the condition of
an `if` or `unless`, after a postfix `if` or `unless`, or before an
operator that checks.

Returns 1 when it does, and 0 otherwise, also when there is no statement.

### canonical

```perl
my $code = canonical(@elements);
```

The significant tokens of some elements, joined by one space, so that two
spellings of one variable, such as `$self->{fh}` and
`$self->{ fh }`, compare equal.

Returns Str, the tokens joined by one space, which is empty when there are no
significant tokens.

# BUGS

Please report any bugs or feature requests on the bugtracker website
[https://github.com/Troglodyne-Internet-Widgets/perl-critic-policy-requirecheckedioopen/issues](https://github.com/Troglodyne-Internet-Widgets/perl-critic-policy-requirecheckedioopen/issues)

When submitting a bug or request, please include a test-file or a
patch to an existing test-file that illustrates the bug or desired
feature.

# AUTHORS

Current Maintainers:

- George S. Baugh <george@troglodyne.net>

# CONTRIBUTOR

troglodyne-robot <trogbot@troglodyne.net>

# COPYRIGHT AND LICENSE

Copyright (c) 2026 Troglodyne LLC

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
