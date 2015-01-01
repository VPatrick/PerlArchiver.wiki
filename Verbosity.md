Ich hab eine Klasse `Verbosity` erstellt. Erstellt euch im Konstruktor eurer Klassen ein Verbosity-Objekt (siehe `Invoker`) und ruft die Methode `verbose(...)` auf.

Der Methode `verbose(...)` könnt ihr eure Nachricht und einen Status übergeben (OK, WARNING, ERROR). Der Status ist optional. Wenn ein Status übergeben wird, dann wird vor die Nachricht ein farbiger Text ausgegeben: OK (grün), WARNING (gelb), ERROR (rot).

Es können Verbosity-Level für bestimmte Grade an zusätzlichen Textausgaben angegeben werden. Im Moment wird nur das Level 0 (aus) bzw. das Level 1 (ein) unterstützt.

Beispiel
-------
```Perl
sub new {
	my ($invocant) = @_;
	my $class = ref($invocant) || $invocant;
	my $self = {
		verbosity => Verbosity->new(0)
	};
	bless ($self, $class);
	return $self;
};
...
$self->{verbosity}->verbose("create");
```

Anmerkung
--------
Das Verbosity-Level wird im Moment durch den Switch -v standardmäßig auf 1 gesetzt. Es wäre denkbar, verschiedene Level durch Angabe eines Arguments zu -v zu unterstützen.