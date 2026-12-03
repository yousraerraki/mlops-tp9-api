# TP09 - Bilan

## Mesures (etapes 6 et 7)

| Mesure                          | req/s | mediane  | p95      |
|---------------------------------|-------|----------|----------|
| Modele charge une seule fois    | 38    | 22.9 ms  | 49.0 ms  |
| Modele recharge a chaque appel  | 8     | 127.0 ms | 181.0 ms |
| 1 processus, 20 clients         | 40    | 490.4 ms | 646.3 ms |
| 2 processus, 20 clients         | 80    | 247.1 ms | 396.9 ms |

## Securite (etapes 9 a 16)

| Pratique             | Attaque            | Brouillon                                   | Version securisee                       |
|----------------------|--------------------|---------------------------------------------|-----------------------------------------|
| 1 HTTPS              | espion             | cle admin et dossier lus en clair           | octets chiffres, illisibles             |
| 2 Cle d'API          | dictionnaire       | cle trouvee en 11 essais                    | 14 essais, tous 401                     |
| 3 Secrets            | docker history     | cle dans le code et dans l'image            | aucune cle dans le code ni l'image      |
| 4 Validation         | entrees piegees    | 3 x 200 absurdes, 3 x 500                   | 6 x 422                                 |
| 5 Limite de debit    | 100 requetes       | 100 x 200                                   | 54 x 200, 46 x 429                      |
| 6 Erreurs discretes  | montant = abc      | 500, 5587 caracteres (chemins, code, libs)  | 422, 151 caracteres                     |
| 7 Sans privileges    | touch dans models/ | root, fichier pirate cree                   | app, Permission denied                  |
| 8 Journal            | lecture des logs   | cle et donnees du client ecrites            | id, version, proba, duree ; 401/422/429 |
