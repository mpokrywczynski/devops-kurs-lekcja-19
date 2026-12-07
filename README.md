# Lekcja 19 – Ansible cz. 2: role, kolekcje, sekrety

| Zadanie | Katalog | Co jest w środku |
|---|---|---|
| 1 – rola nginx z dokumentacją | `zadanie-1/` | rola `roles/nginx` z README, `site.yml` |
| 2 – requirements.yml | `zadanie-2/` | rola z osobnego repo (`v1.0.0`) + 3 kolekcje z przypiętymi wersjami |
| 3 – walidacja wejścia roli | `zadanie-1/roles/nginx/tasks/assert.yml`, opis w `zadanie-3/` | `assert` z komunikatami po polsku |
| 5 – sekrety z vault-id | `zadanie-5/` | `vault.yml` dev / stage / prod, każdy z innym hasłem |

Wymagania: ansible-core 2.17, Ubuntu 22.04 lub 24.04.
