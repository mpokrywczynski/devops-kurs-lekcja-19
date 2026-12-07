# Rola: nginx

Instaluje Nginksa i tworzy hosty wirtualne z listy `nginx_vhosts`:
katalog strony, stronę startową, plik w `sites-available` i link w `sites-enabled`.
Po zmianie konfiguracji przeładowuje Nginksa.

## Wymagania

- Ubuntu 22.04 (jammy) albo 24.04 (noble).
- ansible-core 2.17 lub nowszy. Rola używa tylko modułów `ansible.builtin`, więc nie potrzebuje żadnych kolekcji.
- Uprawnienia roota na serwerze, czyli `become: true` w playbooku.

## Zmienne roli

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `nginx_vhosts` | `[]` | Lista hostów wirtualnych. Każdy element ma klucze `name` (domena), `port` (port) i `root` (katalog strony, ścieżka bezwzględna). |
| `nginx_server_tokens` | `"off"` | Czy pokazywać wersję Nginksa: `"on"` albo `"off"`, w cudzysłowie. |
| `nginx_client_max_body_size` | `1m` | Największe ciało żądania, np. `1m`, `20m`. |
| `nginx_keepalive_timeout` | `65` | Czas utrzymania połączenia keep-alive w sekundach. |
| `nginx_create_index` | `true` | Czy utworzyć prostą stronę `index.html`. Istniejącej strony nie nadpisuje. |

## Zależności

Brak.

## Przykład użycia

Plik `site.yml`:

```yaml
---
- name: Serwer WWW z roli nginx
  hosts: web
  become: true
  roles:
    - role: nginx
      vars:
        nginx_vhosts:
          - name: demo.local
            port: 8090
            root: /var/www/demo.local
```

Plik `inventory.ini`. Konfiguruje komputer, na którym uruchamiasz Ansible:

```ini
[web]
localhost ansible_connection=local
```

Uruchomienie (`-K` pyta o hasło sudo) i sprawdzenie:

```bash
ansible-playbook -i inventory.ini site.yml -K
curl http://localhost:8090
```

Odpowiedź: `<h1>demo.local działa</h1>`.

## Licencja

MIT

