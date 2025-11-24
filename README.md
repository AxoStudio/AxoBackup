# AxoBackup

Plugin Minecraft do automatycznego tworzenia backupów ekwipunku graczy po śmierci. Umożliwia przeglądanie, przywracanie i zarządzanie backupami przez intuicyjne GUI.

## Funkcje

- Automatyczne zapisywanie ekwipunku po śmierci (itemy, zbroja, offhand)
- GUI do przeglądania i przywracania backupów
- Teleportacja do miejsca śmierci
- Eksport/import backupów
- Automatyczne czyszczenie starych backupów
- Konfigurowalne limity i ustawienia

## Wymagania

- **Minecraft**: 1.21+
- **API**: Spigot/Paper
- **Java**: 21

## Funkcje

### Automatyczne Backupy
- Automatyczne zapisywanie wszystkich śmierci graczy
- Pełne informacje: lokalizacja, itemy, czas, świat, przyczyna
- Zapisywanie zbroi, drugiej ręki i całego ekwipunku
- Automatyczne czyszczenie starych backupów
- Limit backupów na gracza (konfigurowalne)

### GUI
- Intuicyjne GUI do przeglądania backupów
- Dynamiczny rozmiar (27-54 sloty)
- Szczegółowe informacje o każdej śmierci
- Podgląd itemów przed przywróceniem

### Komendy
- `/backup <gracz>` - Otwiera GUI backupów gracza
- `/backup reload` - Przeładowuje konfigurację
- `/backup death <gracz>` - Pokazuje ostatnie 5 śmierci
- `/backup tp <gracz>` - Teleportuje do gracza
- `/backup restore <gracz> <id>` - Przywraca backup
- `/backup list <gracz/all>` - Listuje backupy
- `/backup clear <gracz> [id]` - Usuwa backupy
- `/backup clearall` - Usuwa wszystkie backupy
- `/backup info <gracz> <id>` - Informacje o backupie
- `/backup preview <gracz> <id>` - Podgląd backupu
- `/backup export <plik>` - Eksportuje backupy
- `/backup import <plik>` - Importuje backupy
- `/backup stats` - Wyświetla statystyki backupów

## Instalacja

1. Pobierz plik `AxoBackup-1.0.jar`
2. Umieść w folderze `plugins/` serwera
3. Uruchom serwer
4. Skonfiguruj pliki w `plugins/AxoBackup/`

## Konfiguracja

### config.yml
```yaml
max-backups-per-player: 50  # Limit backupów na gracza
auto-cleanup:
  enabled: true
  days: 30  # Usuń backupy starsze niż 30 dni
date-format: "dd.MM.yyyy"
time-format: "HH:mm:ss"
restore:
  auto-equip-armor: true      # Automatycznie zakładaj zbroję
  auto-equip-offhand: true    # Automatycznie zakładaj offhand
```

### messages.yml
Wszystkie wiadomości pluginu można dostosować w tym pliku.

## Uprawnienia

- `axobackup.use` - Podstawowe komendy (domyślnie: op)
- `axobackup.admin` - Komendy administracyjne (domyślnie: op)
- `axobackup.reload` - Przeładowanie konfiguracji (domyślnie: op)
- `axobackup.export` - Eksport/import backupów (domyślnie: op)

## Wsparcie

W razie problemów sprawdź:
1. Logi serwera w `logs/latest.log`
2. Plik `plugins/AxoBackup/backups.yml`
3. Uprawnienia graczy

## Licencja

Gdy plugin zostanie zpiracony podejmniemy odpowiednie kroki. Jesli pluginu nie zakupiłeś
prosimy o wykasowanie go gdyż używanie pluginu bez licencji jest niezgodne z prawem.
