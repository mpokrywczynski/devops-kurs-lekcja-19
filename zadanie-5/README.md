# Zadanie 5 – sekrety per środowisko z vault-id

Każde środowisko ma własny zaszyfrowany plik i własne hasło:

| Środowisko | Plik z sekretem | Etykieta | Hasło (poza repo) |
|---|---|---|---|
| dev | `environments/dev/group_vars/all/vault.yml` | `dev` | `~/.ansible/vault-dev.txt` |
| stage | `environments/stage/group_vars/all/vault.yml` | `stage` | `~/.ansible/vault-stage.txt` |
| prod | `environments/prod/group_vars/all/vault.yml` | `prod` | `~/.ansible/vault-prod.txt` |

Obok każdego `vault.yml` leży jawny `main.yml`: widać w nim nazwy zmiennych
(`db_haslo: "{{ vault_db_haslo }}"`), ale nie wartości.
`ansible.cfg` ma `vault_identity_list` z trzema plikami haseł, więc nie trzeba podawać
`--vault-id` przy każdym uruchomieniu.

## Uruchomienie

    ansible-playbook -i environments/dev/inventory.ini site.yml

Hasłem dev nie da się uruchomić prod:

    ANSIBLE_VAULT_IDENTITY_LIST=dev@~/.ansible/vault-dev.txt \
      ansible-playbook -i environments/prod/inventory.ini site.yml

Wynik: `ERROR! Decryption failed (no vault secrets were found that could decrypt)`.

## Nadanie dostępu nowej osobie

1. Ustal, do których środowisk ma mieć dostęp (np. tylko dev).
2. Przekaż jej hasło tylko tych środowisk – przez menedżer haseł, nie mailem ani na czacie.
3. Osoba zapisuje hasło w pliku poza repo i zabezpiecza go:

       nano ~/.ansible/vault-dev.txt
       chmod 600 ~/.ansible/vault-dev.txt

4. Pozostałych plików nie ma. Ansible wypisze ostrzeżenie `...vault-prod.txt was not found`,
   dev zadziała, a prod skończy się błędem `Decryption failed`.

Odebranie dostępu = rotacja hasła (niżej) **i** zmiana samych sekretów w `vault.yml`,
bo ta osoba mogła je już odczytać.

## Rotacja hasła (ansible-vault rekey) – przykład dla prod

    openssl rand -base64 24 > ~/.ansible/vault-prod-nowe.txt
    chmod 600 ~/.ansible/vault-prod-nowe.txt
    ansible-vault rekey --new-vault-id prod@~/.ansible/vault-prod-nowe.txt \
      environments/prod/group_vars/all/vault.yml
    mv ~/.ansible/vault-prod-nowe.txt ~/.ansible/vault-prod.txt
    ansible-playbook -i environments/prod/inventory.ini site.yml
    git commit -am "chore: rotate prod vault password"

Na koniec nowe hasło dostają osoby z dostępem do prod.
Nie dodawaj `--encrypt-vault-id prod` do `rekey` – Ansible wziąłby wtedy stare hasło `prod`
z `ansible.cfg` i plik zostałby zaszyfrowany starym hasłem, mimo komunikatu `Rekey successful`.
