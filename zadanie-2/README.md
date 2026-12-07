# Zadanie 2 – requirements.yml z przypiętymi wersjami

Rola nginx z zadania 1 jest w osobnym repozytorium
[ansible-role-nginx](https://github.com/mpokrywczynski/ansible-role-nginx) z tagiem `v1.0.0`.

`requirements.yml` przypina wersje:

| Co | Wersja |
|---|---|
| rola `nginx` (Git) | `v1.0.0` |
| `community.general` | `10.7.9` |
| `community.postgresql` | `3.9.0` |
| `ansible.posix` | `1.6.2` |

`ansible.cfg` każe szukać ról w `./roles` i kolekcji w `./collections`.
Oba katalogi są w `.gitignore` – źródłem prawdy jest `requirements.yml`, nie kopia kodu.

## Uruchomienie

    ansible-galaxy install -r requirements.yml
    ansible-playbook -i inventory.ini site.yml -K

## Test odtwarzalności

    rm -rf roles/ collections/
    ansible-galaxy install -r requirements.yml
    ansible-playbook -i inventory.ini site.yml -K

Playbook kończy się `changed=0`, czyli działa tak samo jak przed usunięciem.
