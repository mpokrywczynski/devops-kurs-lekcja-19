# Zadanie 3 – walidacja wejścia roli

Do roli nginx z zadania 1 doszedł plik `zadanie-1/roles/nginx/tasks/assert.yml`.
`tasks/main.yml` importuje go jako pierwszy, z tagiem `always`
(działa też przy `--tags`).

Co sprawdza, zanim cokolwiek zmieni na serwerze:

| Sprawdzenie | Warunek |
|---|---|
| system | Ubuntu 22.04 lub nowszy |
| `nginx_vhosts` | lista |
| każdy host wirtualny | ma `name`, `port` 1–65535 i `root` zaczynający się od `/` |
| `nginx_server_tokens` | `"on"` albo `"off"` |
| `nginx_client_max_body_size` | liczba, opcjonalnie z `k` albo `m` |
| `nginx_keepalive_timeout` | liczba sekund 1–300 |
| `nginx_create_index` | `true` albo `false` |

Komunikaty są po polsku i mówią, którą zmienną poprawić i jaką ma teraz wartość.

## Test z błędną wartością

    cd zadanie-1
    ansible-playbook -i inventory.ini site.yml -K -e nginx_server_tokens=wylacz

Wynik: playbook zatrzymuje się na zadaniu `Sprawdź nginx_server_tokens`, przed instalacją
i zmianą plików:

    nginx_server_tokens musi mieć wartość "on" albo "off" (w cudzysłowie), a ma: wylacz.
