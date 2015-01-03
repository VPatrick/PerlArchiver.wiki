Mit der Klasse `Message` können Meldungen farbig formatiert auf der Konsole ausgegeben werden.

**Methoden:**
* message(message : string, [state : string])
* ok(message : string) : string
* warning(message : string) : string
* error(message : string) : string

**Beispiel:**
```Perl
sub new {
    my ($invocant) = @_;
    my $class = ref($invocant) || $invocant;
    my $self = {
        verbosity => Verbosity->new,
	message => Message->new,
	utils => Utils->new
    };
    bless ($self, $class);
    return $self;
};
...
if ($timestamp !~ m/^\d{4}_\d{2}_\d{2}_\d{2}_\d{2}_\d{2}/i) {
    print $self->{message}->error("No valid timestamp: yyyy_mm_dd_HH_MM_SS");
    exit;
}
```