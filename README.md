# OPSW11

Narzędzie do konserwacji i naprawy Windows 10 i 11, napisane w C# (WPF, .NET 10). Zbiera
w jednym oknie typowe czynności serwisowe: czyszczenie plików tymczasowych, SFC, DISM, reset
Windows Update i stosu sieciowego. Nie trzeba pamiętać poleceń ani uruchamiać ich osobno.

Aplikacja wymaga uprawnień administratora (prosi o nie przez UAC przy starcie) i przed każdą
operacją zmieniającą system tworzy punkt przywracania.

## Funkcje

- **Szybka naprawa**: bezpieczne czyszczenie jednym kliknięciem, bez restartu. Usuwa pliki
  tymczasowe użytkownika i systemu, Prefetch, pamięć podręczną DNS oraz pobrane pliki
  Windows Update.
- **Zaawansowana naprawa**: kolejno uruchamia `sfc /scannow`, `DISM /RestoreHealth`, pełny
  reset Windows Update oraz reset Winsock i TCP/IP przez `netsh`.
- **Naprawa własna**: dowolny wybór spośród 14 pojedynczych operacji (czyszczenie, sieć, naprawa
  systemu, usługi, TRIM i defragmentacja dysku).
- **Pulpit**: bieżące użycie procesora, pamięci RAM i dysku C: oraz czas pracy systemu.
- **Logi**: dziennik sesji z filtrowaniem i eksportem. Pliki logów trafiają do
  `%APPDATA%\OPSW11\Logi` i są usuwane po 30 dniach.

Każdy dłuższy krok można anulować. Anulowanie kończy całe drzewo procesów potomnych, więc
w tle nie zostaje żaden uruchomiony z uprawnieniami `sfc` ani `dism`. Interfejs jest dostępny
po polsku, angielsku, niemiecku, hiszpańsku, francusku i ukraińsku, w jasnym i ciemnym motywie.
Oba wybory są zapisywane w `%APPDATA%\OPSW11\settings.json`.

## Budowanie

Wymagany jest .NET 10 SDK na Windowsie.

```bash
cd OPSW11
dotnet build -c Release

# pojedynczy, samodzielny plik .exe w katalogu dist/
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o dist/
```

## Bezpieczeństwo

Aplikacja działa z uprawnieniami administratora, dlatego ograniczyłem możliwości jej nadużycia:

- narzędzia systemowe (`sc.exe`, `net.exe` i inne) są zawsze wywoływane pełną ścieżką
  z `System32` (`Helpers/SystemPaths.cs`), nigdy przez zmienną `PATH`,
- nazwy usług i litery dysków są walidowane, zanim trafią do argumentów wiersza poleceń,
- manifest wymaga uprawnień administratora, więc aplikacja nie uruchomi się z niepełnymi
  uprawnieniami.

## Struktura

- `Services/`: po jednej klasie na obszar (czyszczenie, naprawa, sieć, dysk, kopie zapasowe,
  usługi, logi, ustawienia),
- `Views/`: pięć ekranów aplikacji,
- `Localization/`: tłumaczenia i rozszerzenie znaczników `{loc:Loc Key}`, które zmienia język
  bez restartu.

Zmiany w kolejnych wersjach opisuje [CHANGELOG.md](CHANGELOG.md).

## Licencja

MIT
