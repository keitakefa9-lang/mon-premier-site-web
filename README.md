# Mes Aides Étudiant

Simulateur qui aide les jeunes et étudiants en France à repérer les aides nationales et régionales auxquelles ils peuvent avoir droit.

## Ouvrir l'application
Double-clique sur `index.html`. Une connexion internet est nécessaire : React, Tailwind et les icônes sont chargés depuis un CDN.
Il n'y a rien à installer et pas d'étape de build.

## Confidentialité
Tout fonctionne dans le navigateur. Les réponses restent dans la mémoire de la page : pas de serveur, pas de cookies, pas de localStorage.
Elles s'effacent dès qu'on ferme la page.

## Où modifier quoi (dans `index.html`)
| Section | Contenu |
|---|---|
| `1. DONNÉES` | `BAREME_BOURSE` (montants des échelons), `QUESTIONS`, `REGIONS`, `AIDES_REGIONALES`, `LIENS` |
| `2. MOTEUR` | `estimerBourse`, `estimerAPL`, `aidesNationales`, `aidesSocleRegional`, `computeAides` |
| `3. INTERFACE` | Composants React : `Accueil`, `Questionnaire`, `Resultats`, `AideCard`, `ExportModal` |

Pense à mettre à jour `DATE_VERIFICATION` quand tu revérifies les montants.

## Écarts volontaires avec le cahier des charges initial
- **Pass Culture** : 150 € à 18 ans (+50 € de bonus pour les boursiers ou en situation de handicap) et 50 € à 17 ans. C'est le barème en vigueur depuis le 1er mars 2025 ; les 300 € n'existent plus.
- **Repas à 1 €** : ouvert à tous les étudiants depuis mai 2026, plus seulement aux boursiers.
- **Prime d'activité** : le seuil pour les étudiants et apprentis est d'environ 1 117 € net (78 % du SMIC, avril 2026).
- **Aide au mérite** : 900 €/an. Une question complémentaire sur la mention « Très bien » n'apparaît que pour les boursiers en Bac+1.
- **Question du loyer** : elle est masquée quand on vit chez ses parents.
- **AMI** : son montant (≈ 400 €/mois) est fixé par chaque établissement. Elle est affichée mais n'est pas comptée dans les totaux.
- **Échelon de bourse** : c'est une estimation simplifiée (revenus + distance + enfant à charge). Seul le simulateur CROUS fait foi.
- **Aides régionales** : leurs noms et conditions changent souvent. Les liens mènent aux sites officiels des régions, et les conditions sont à vérifier.
