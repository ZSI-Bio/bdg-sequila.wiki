# Pileup format danych:
Pileup przekazuje informację o uliniowionych odczytach zagregowaną na poziomie pozycji z referencji.
Może później służyć do identyfikacji wariantów oraz określenia genotypów.

UWAGA! przy liczeniu pileup należy podać sekwencję referencyjną identyczną jaka by≥a użyta do mapowania.

#### FORMAT samtools:
```
1	215906535	G	21	,,A,.,,,.,,..,.,,,.,.	;6>;<6:93=<<9==3?2:=?
1	215906536	T	17	,,,$,.,,,,..,.g.,.	?>?=7;@;??07:7;7?
1	215906537	G	19	,$,,.,,.,,a.,.,,,.,.	::=?;;5>=@D>?>?4>>@
1	215906538	G	19	,,.,,,.,,..,.,,,.,.	::7:<5>><<?==>?2:<?
1	215906539	C	14	,,$.,,,+1g,,....,.	6;244.76>15:6:
...
1	215906565	C	17	,....,.........^].^F.	=428>6>==C>?=/?<>
```

1. nr chromosomu
1. numer pozycji na chromosomie
1. nukleotyd w referencji
1. głębokość pokrycia na wskazanej pozycji
1. zakodowana zgodność z REF
     * . zgodność na łancuchu fwd
     * , zgodność na łancuchu rev
     * A/T/G/C zmiana na łańcuchu fwd
     * a/t/g/c zmiana na łańcuchu rev
     * ^ start odczytu (a za nim phred mapping quality)
     * $ koniec odczytu
     * +liczba i sekwencja insercja po tej bazie, jej długość i sekwencja
     * -liczba delecja po tej bazie, jej długość
     * * delecja w tym miejscu
1. Jakość identyfikacji baz

#### FORMAT bdg
```
1	215906535	G	21	G:20 A:1	
1	215906536	T	17	T:17	
1	215906537	G	19	G:16, g:1, a:1	
1	215906538	G	19	G:10 A:9	
```
Konsekwencje zagregowanego formatu:
* szybki dostęp do agregatów per baza
* brak informacji o jakości baz
* brak informacji o początkach/końcach odczytów
* brak informacji o kolejności odczytów
* jak zapisać delecje/insercje ? jako osobna kolumna 

### Resources:
[Pileup format docs](http://samtools.sourceforge.net/pileup.shtml)