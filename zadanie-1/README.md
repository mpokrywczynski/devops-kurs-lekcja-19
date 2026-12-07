# Zadanie 1 – rola nginx z dokumentacją

Rola `roles/nginx` instaluje Nginksa i tworzy hosty wirtualne z listy `nginx_vhosts`.
Opis roli, tabela zmiennych i przykład użycia: [roles/nginx/README.md](roles/nginx/README.md).

- `defaults/main.yml` – zmienne roli, przy każdej komentarz,
- `meta/main.yml` – autor, licencja, platformy (Ubuntu 22.04 i 24.04),
- `site.yml` + `inventory.ini` – przykład użycia na tym samym komputerze.

## Uruchomienie

    ansible-playbook -i inventory.ini site.yml --check --diff -K
    ansible-playbook -i inventory.ini site.yml -K
    curl http://localhost:8090

Sprawdzone w WSL (Ubuntu 22.04): pierwszy przebieg tworzy stronę `demo.local` na porcie 8090,
drugi daje `changed=0`. `ansible-lint` – 0 błędów.
