[ref:overleaf]: https://www.overleaf.com/latex/templates/wut-thesis/vfvvdqztfqbt
[ref:current-zip]: https://github.com/ArturB/WUT-Thesis/releases/tag/2.1.0
[ref:alpha-zip]: https://github.com/ArturB/WUT-Thesis/releases/tag/2.1.0
[ref:main-tex]: https://github.com/ArturB/WUT-Thesis/blob/master/main.tex
[ref:cls-file]: https://github.com/ArturB/WUT-Thesis/blob/master/eiti/eiti-thesis.cls
[ref:makefile]: https://github.com/ArturB/WUT-Thesis/blob/master/Makefile

[ref:tex-dir]: https://github.com/ArturB/WUT-Thesis/tree/master/tex
[ref:pdfs-dir]: https://github.com/ArturB/WUT-Thesis/tree/master/pdfs
[ref:releases-dir]: https://github.com/ArturB/WUT-Thesis/tree/master/releases

[ref:issues]: https://github.com/ArturB/WUT-Thesis/issues
[ref:releases]: https://github.com/ArturB/WUT-Thesis/releases

[ref:texlive]: https://www.tug.org/texlive/
[ref:miktex]: https://miktex.org/
[ref:texstudio]: https://www.texstudio.org/
[ref:vscode]: https://code.visualstudio.com/

Z szablonu można korzystać na dwa sposoby:
- w przeglądarce, za pomocą narzędzia [Overleaf][ref:overleaf];
- lokalnie, samodzielnie instalując wymagane pakiety i kompilując szablon.

Z uwagi na prostotę użycia, rekomenduję Wam korzystanie z Overleafa, gdy tylko jest to możliwe (tzn. gdy dostępna tam wersja nie jest zbyt stara w porównaniu do wersji dostępnej na repozytorium). 

Niezależnie od tego, na każdej z tych platform szablon można skompilować za pomocą jednego z trzech popularnych kompilatorów LaTeXa:
- pdfTeX;
- LuaTeX;
- XeTeX.

Najlepsze rezultaty daje kompilacja za pomocą LuaTeXa; pdfTeX daje wynik bardzo podobny do LuaTeXa, ale nie przenosi automatycznie jednoliterowych wyrazów do nowej linii. Kompilacja za pomocą XeTeXa jest niezalecana z uwagi na niedoskonałą obsługę czcionek. Więcej informacji nt. kompilatorów znajduje się w [tym rozdziale](#kompilatory). 

## Overleaf
Szablon jest dostępny na platformie webowej [Overleaf][ref:overleaf], co umożliwia korzystanie z niego bez konieczności instalacji TeXa na własnej maszynie.

![](https://i.imgur.com/z1wV4sC.png)

Niestety wersja dla Overleafa nie zawsze jest aktualna, z uwagi na długotrwały proces aktualizacji: po wysłaniu zgłoszenia do supportu, pracownik Overleafa musi samodzielnie obejrzeć uploadowany szablon i ręcznie go zatwierdzić. Na dzień 15.01.2020, wersja dostępna na Overleafie pokrywa się z aktualną wersją stabilną 2.1.0 i zawiera wszystkie niezbędne funkcje. Ale warto wiedzieć, że czasem wersja na Overleafie może być przestarzała. 

### Aktualizacja do TeX Live 2019
Dotychczas Overleaf wykorzystywał TeX Live 2018, ale [23 stycznia 2020 roku Overleaf zaktualizował go](https://www.overleaf.com/blog/tex-live-2019-upgrade-january-2020) do wersji 2019.

Jeżeli stworzyłeś swój projekt przed 23 stycznia 2020 roku, to wystarczy go sklonować. Nowa kopia projektu będzie wykorzystywała już TeX Live'a 2019.

Wersja 2019 jest niezbędna, jeżeli korzystasz z funkcji ```\captionsetup```. Możesz przeczytać o tym problemie [tutaj](https://github.com/ArturB/WUT-Thesis/issues/36).

## Lokalnie
Najnowsza wersja szablonu jest zawsze dostępna w zakładce [Releases][ref:releases].

### Instalacja LaTeXa
Aby skompilować szablon na własnej maszynie należy zainstalować sobie LaTeXa:
- [texlive][ref:texlive] lub [MikTeX][ref:miktex] na Windowsie;
- [texlive][ref:texlive] na Linuxie.

W innych konfiguracjach póki co nie próbowałem, w szczególności nie gwarantuję wsparcia dla systemów Apple'a. Z macOS-em radzisz więc sobie sam(a).

#### Windows 7/8/10: texlive
1. Zainstaluj TeX Live z [tej strony][ref:texlive], klikając w link z napisem _install-tl-windows.exe_.
2. Uruchom aplikację *_install-tl-windows.exe_* i zainstaluj TeX Live wraz ze wszystkimi pakietami

![](https://i.imgur.com/OmpChxg.png)

3. Po zakończeniu instalacji, możesz zweryfikować jej poprawność: uruchom TeX Live Manager (GUI) lub tlmgr (w wierszu poleceń) i sprawdź, czy TeX Live ma zainstalowane poniższe pakiety:

```
biber latexmk collection-bibtex-extra collection-fonts-extra collection-latex-extra collection-lang-polish
```

**UWAGA:** TeX Live ze wszystkimi pakietami waży około 6,5 GB. Z tego powodu pełna instalacja zajmuje ponad półtorej godziny. Miej to na uwadze, planując sobie swój czas. 

#### Windows 7/8/10: miktex
1. Zainstaluj MikTeX [ze strony głównej](https://miktex.org/download).
2. Uruchom konsolę MikTeX Console i zaktualizuj wszystkie pakiety (zakładka "Updates").
3. Zaintaluj poniższe pakiety (zakładka "Packages"):
    * *latexmk* (do kompilacji),
    * *cm-super* (do używania czionek o dynamicznej wielkości).
4. W menu górnym "Tasks" kliknij kolejno:
    * "Refresh file name database",
    * "Refresh font map files",
    * "Update package database".

<p align="center">
<img src="https://i.imgur.com/F3pVWDa.png">
</p>

Jeżeli czas oczekiwania na kompilację jest zbyt długi, należy przeinstalować MikTeXa.

#### Zmiana dystrybucji
Jeżeli masz na komputerze zainstalowane obie powyższe dystrybucje LaTeXa, TeXStudio i inne programy tego typu wykorzystują tą, której ścieżka znajduje się bliżej początku zmiennej środowiskowej *PATH*. Aby zmienić wykorzystywaną dystybucję należy zmienić kolejność tych ścieżek w *PATH*. Jeżeli jedna z nich znajduje się w zmiennej systemowej *PATH*, a druga w lokalnej - *Path*, usuń tą w systemowej i dopisz na końcu lokalnej.

### IDE
Po zainstalowaniu LateXa, należy wyposażyć się jeszcze w IDE/edytor. Dostępne są dwa porządne edytory, w których szablon działa tak jak powinien: [TeX Studio][ref:texstudio] oraz [VS Code][ref:vscode]. Możliwa jest również kompilacja z linii poleceń za pomocą [Makefile][ref:makefile].

#### TeX Studio
Kompilacja szablonu na TeX Studio jest bardzo prosta: po zainstalowaniu LaTeXa, wystarczy uruchomić środowisko, a następnie przejść do: *Opcje -> Konfiguruj TeX Studio -> Zbuduj*, i ustawić:
- Kompilator domyślny: Latexmk
- Domyślne narzędzie bibliografii: Biber

![](https://i.imgur.com/qycveue.png)

Następnie kompilujesz szablon wciskając F5 i wszystko powinno działać bezbłędnie *out of the box*.

Jeżeli wynikowy szablon PDF nie zawiera bibliografii, skompiluj plik "\*.bib", wciskając F8, a następnie znowu F5.

#### VS Code
Aby VS Code poradził sobie z kompilacją LaTeXa, należy zainstalować dla niego wtyczkę [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop). Proces kompilacji kodu do pliku PDF uruchamiany jest automatycznie po każdym zapisie.

![](https://i.imgur.com/0j5VVCl.png)

Niestety, w VS Code są pewne problemy z wtyczką do podglądu PDF w czasie rzeczywistym: często po skompilowaniu szablonu obraz się nie odświeża i należy ręcznie zamknąć kartę i otworzyć ją ponownie.

Kompilacja za pomocą "latexmk" w VS Code wykorzystuje Perla. Aby skompilować szablon za pomocą tego właśnie pakietu, należy zainstalować Perla. Zalecany jest open-source'owy [Strawberry Perl](http://strawberryperl.com/). To samo tyczy się Atoma.

#### Makefile
Można również skompilować szablon z linii poleceń za pomocą [Makefile][ref:makefile]:

```
make pdf
```

albo

```
make lua
```

dla kompilacji z użyciem LuaTeX.

Na Windowsie *make* jest dostępny w msys, instalujesz go najlepiej za pomocą [git-scm](https://git-scm.com/). Można go również pobrać za pomocą *chocolatey*. W tym celu:
1. Uruchom konsolę PowerShell i wykonaj komendę: ```Set-ExecutionPolicy AllSigned```
2. Zainstaluj chocolatey według [tej instrukcji](https://chocolatey.org/courses/installation/installing?method=installing-chocolatey?quiz=true). Po wpisaniu komendy ```choco -?``` powinny ukazać się informację o wersji chocolatey.
3. Wykonaj w cmd.exe na prawach administratora komendę: ```choco install make```.

## Kompilatory
Możliwa jest kompilacja z użyciem trzech głównych kompilatorów: [pdfTeX](https://www.tug.org/applications/pdftex/), [LuaTeX](http://www.luatex.org/) oraz [XeTeX](http://xetex.sourceforge.net/). Pewne funkcje dostępne są jednak tylko w niektórych kompilatorach:
* kompilacja na **pdfTeX** oraz **LuaTeX** daje *prawie* takie same rezultaty, co - dzięki zastosowaniu techniki [microtypingu](https://ctan.org/pkg/microtype) i [innych takich bajerów](https://en.wikipedia.org/wiki/Kerning) - gwarantuje epicki wygląd całego dokumentu.
* Na **LuaTeX** dodatkowo działa funkcja automatycznego przenoszenia jednoliterowych wyrazów do nowej linii, zgodnie z tradycyjnym zaleceniem polskiej typografii. Funkcja ta nie działa na pdfTeX, ze względu na brak możliwości oskryptowania dokumentu w języku Lua. Kompilacja LuaTeX-em jest jednak również znacznie dłuższa niż w pdfTeX.
* kompilator **XeTeX** daje możliwość stosowania własnych czcionek, czego nie zapewnia pdfTeX. Niestety, na XeTeX-u niedostępna jest część niskopoziomowych funkcji TeX-a, przez co, jeśli chodzi o końcowy rezultat, jestem w stanie zagwarantować co najwyżej [dramat](https://i.imgur.com/8yEWodB.jpg). Dlatego, jeżeli masz potrzebę zastosowania innego kompilatora niż pdfTeX (do czego nie zachęcam, bo nie ma po co) - to ogranicz się raczej do LuaTeX-a.

**Zalecam zatem następujący workflow:**
1. Bieżąca kompilacja podczas tworzenia dokumentu w pdfTeX;
2. Kompilacja końcowej wersji za pomocą LuaTeX-a.

Powyższe zalecenia dotyczą obu sposobów korzystania z szablonu: w przeglądarce (Overleaf) oraz lokalnie.
