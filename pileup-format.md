# Pileup format danych:
Pileup przekazuje informację o uliniowionych odczytach zagregowaną na poziomie pozycji z referencji.
Może później służyć do identyfikacji wariantów oraz określenia genotypów.

UWAGA! przy liczeniu pileup należy podać sekwencję referencyjną identyczną jaka by≥a użyta do mapowania.

#### FORMAT samtools:
```
1	215906528	G	21	,,,,,,,,.,,,.,,..,.,,	;=?./:?>>;=7?>>@A?==:
1	215906529	A	18	,,,,,,,,.,,,,,..,.	D>AA:@A>9>?;;?>>@=
1	215906530	G	21	,$,,,,,,,.,,.,,..,.,,,	<=?>/;?=><7?>>@B>=6>5
1	215906531	A	18	,,$,,$,,,.,,,.,,..,.	>?A7@A?:>@6:@?>B@=
1	215906532	G	20	,,$,,,.,,,.,,..,.,,,^F.	=?;?><<=;?>>?B?>?=1;
1	215906533	A	17	,,,,.,,,.,,..,..^],	>@A@;?@2:@?7B<8>7
1	215906534	G	19	,,,,.,,.,,..,.,,,,^].	=9?<>;;?>=@B>>??13>
1	215906535	G	21	,,,,.,,,.,,..,.,,,.,.	;6>;<6:93=<<9==3?2:=?
1	215906536	T	17	,,,$,.,,,,..,.g.,.	?>?=7;@;??07:7;7?
1	215906537	G	19	,$,,.,,.,,..,.,,,.,.	::=?;;5>=@D>?>?4>>@
1	215906538	G	19	,,.,,,.,,..,.,,,.,.	::7:<5>><<?==>?2:<?
1	215906539	C	14	,,$.,,,+1g,,....,.	6;244.76>15:6:
1	215906540	G	20	,.,,,.,,..,.,,,.,.^:.^F.	:5<:88>=89>8>?:5=8;9
1	215906541	G	20	,.,,,.,,..,.,,,.,...	99<:7;>=3?>=>?3:>?9A
1	215906542	G	20	,.,,,.,,..,.,,,.,...	:7<:=?>=8<>=>>29=:9A
1	215906543	G	19	,.,,,,,..,.,,,.,...	:;<9:>=<?>=>>5:=?4B
1	215906544	G	21	,.,,,.,,..,.,,,.,...^:.	89<94.>=9<>=>>8:=:4B?
1	215906545	G	21	,.,,,.,,..,.,,,.,...^S.	88?<;5>=9?>=>>6:=>B2?
1	215906546	G	23	,.,$,,.,,..,.,,,.,.C...^F,	:7=727>=94;<==3:<;5C?<9
1	215906547	C	15	gGg$,GggGG,,....	<;80;><9=86=C>=
1	215906548	G	19	c$,ccC.,.,,,.,....,^].	;58610=7=>75=7<463;
1	215906549	G	22	.,.$,$,..,.,,,.,.....,.^].	13;==9;><=>76=79C?;8<6
1	215906550	G	21	.,,..,.,,,.,.....,..^:.	7:>6>><==;9=69C?=.;?;
1	215906551	G	18	.,,$.,.,,,.,.......	75;:>;==79=7C?E;:;
1	215906552	G	19	.,.$.,.,,,.,........	9597><==69=<9D8E;99
1	215906553	G	16	.,$,.,,,.,.......	54:=<<69<<C?=;9;
1	215906554	C	15	G,,,,A,....,...	2@<<4/>4E854>9<
1	215906555	G	16	.$aaaaaA.AAAaAAA^:A	2@>?8?;<:335?:A>
1	215906556	G	17	,.,,,.,..$...,....	><==;5=?9H>L;>:;B
1	215906557	G	15	,$.,,,,...,....^].	>;<;;<6D61<>BB=
1	215906558	T	13	,$,g,..,.....^].	:>;>397=927@?
1	215906559	G	16	,,.,....,......^].	=;;=8@AN;?=AD@A<
1	215906560	G	15	,,,....,.......	><=7D>S;=8=B?7>
1	215906561	A	13	,$,,...,......	:@?.>4>>;E@A<
1	215906562	G	15	,,....,.......^:.	9<<A=O:?><D?@>?
1	215906563	T	13	,,..,.......^F.	?<.71?7@<?@7>
1	215906564	C	15	,$,...,.........	;98317@0CF>@=6?
1	215906565	C	17	,....,.........^].^F.	=428>6>==C>?=/?<>
1	215906566	T	18	,...,...........^F.^],	<<8B:B=EB@??=A@??2
1	215906567	A	18	,.T.,............,	@A4R@>::C>@=@>>;=>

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


#### FORMAT gatk
##### wersja podstawowa

```
1 215906528 G GGGGGGGGGGGGGGGGGGGGGG ;=?./:?>>;=7?@>>@A?==: 
1 215906529 A AAAAAAAAAAAAAAAAAAAAAAA D>AA:@A>9>?;,B;?>>@=%&$ 
1 215906530 G GGGGGGGGGGGGGGGGGGGGGGG <=?>/;?=><7#?@>>@B>=6>5 
1 215906531 A AAAAAAAAAAAAAAAAAAAGAA >?A7@A?:>@6:B@?>B@=%%% 
1 215906532 G GGGGGGGGGGGGGGGGGGGGG =?;?><<=;?A>>?B?>?=1; 
1 215906533 A AAAAAAAAAAAAAAAAAGGAA >@A@;?@2:C@?7B<8%(%>7 
1 215906534 G GGGGGGGGGGGGGGGGGGGGGG =9?<>;;-??>=@B>>??1+3> 
1 215906535 G GGGGGGGGGGGGGGGGGGGGGG ;6>;<6:93>=<<9==3?2:=? 
1 215906536 T TTTTTTTTCTTTTTTTTGGTTT ?>?=7;@%#@;??07:,7(;7? 
1 215906537 G GGGGGGGGGGGGGGGGGGGGG ::=?;;%5?>=@D>?>?4>>@ 
1 215906538 G GGGGGGGGGGGGGGGGGGGG ::7:<5>?><<?==>?2:<? 
1 215906539 C CCCCCCCCCCCCCCGGGCCC 6;244.'976>1*5)+#:6: 
1 215906540 G GGGGGGGGGGGGGGGGGGGGG :5<:88?>=89>8>?:5=8;9 
1 215906541 G GGGGGGGGGGGGGGGGGGGGG 99<:7;?>=3?>=>?3:>?9A 
1 215906542 G GGGGGGGGGGGGGGGGGGGGG :7<:=??>=8<>=>>29=:9A 
1 215906543 G GGGGGGGGGGGGGGGGGGGGG :;<9:,?>=<?>=>>5:=?4B 
1 215906544 G GGGGGGGGGGGGGGGGGGGGGG 89<94.?>=9<>=>>8:=:4B? 
1 215906545 G GGGGGGGGGGGGGGGGGGGGGGG 88?<;5?>=9?>=>>6:=>*B2? 
1 215906546 G GGGGGGGGGGGGGGGGGGGCGGGG :7=727@>=94;<==3:<;5C?<9 
1 215906547 C GGGCGCGGGGCCCCGCCCCCCCC <;80;9><9=8$($%)6=,C>=) 
1 215906548 G CGGGGCCCGGGGGGGGGGGGGGGG ;-5%@8610=7=>75=7*<463?; 
1 215906549 G GGGGGGGGGGGGGGGGGGGGGGGG 13;?==9;><=>76=79C?;8=<6 
1 215906550 G GGGGGGGGGGGGGGGGGGGGGGG 7:>6>><==;9=69C?8.;;?;& 
1 215906551 G GGGGGGGGGGGGGGGGGGGGGGG 75;,:>;==79=7,C?5(:;:;1 
1 215906552 G GGGGGGGGGGGGGGGGGGGGGG 9597><==69=<9D87*:;99/ 
1 215906553 G GGAGGGGGGGGGGGGGGGGGG 54*:=<<69<<,C?9';;9;% 
1 215906554 C GCGCCCACCACCCCCCCCC 2@%<<4/>4,E834<>9<# 
1 215906555 G GAAAAACAAGAAAAAAAAAA 2@$>?8*?;<:315=?:A#> 
1 215906556 G GGGGGGGGGGGGGGGGGGG ><==;5=?9H><;=>:;1B 
1 215906557 G GGGGGGGGGGGGGGGGGGG >;<;;&<6D$21;<>B%B= 
```
* Nie ma info o pokryciu 
* Nie ma rozroznienia na kierunek łańcucha
* Nie ma oznaczeń początku i końca odczytu
* Jak oznaczane są INSERCJE?????? (--output-insert-length=true)

(wydaje się, że GATK ma inne wartości domyślne niż samtools, inne są wyniki)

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