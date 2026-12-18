# Dépenses Fibre

Application web pour la situation de dépense quotidienne du Département Fibre Optique : fiches Backbone et FTTH, consolidation, export Excel et PDF.

Développée par Adel Sidi M'Hamed pour le Département Fibre Optique de RIMATEL, en Mauritanie.

> **Outil interne : le code source n'est pas publié.** Les captures ont été faites avec des données fictives (noms et numéros inventés).

## Aperçu

![Fiche Backbone](captures/01-fiche-backbone.png)
*Fiche du jour du service Backbone : membres de chaque équipe, fonction et montant.*

![Fiche FTTH](captures/02-fiche-ftth.png)
*Fiche du service FTTH, avec le numéro SEDAD de chaque bénéficiaire.*

![Consolidation](captures/03-consolidation.png)
*Consolidation de la journée : total à transmettre à la Direction Financière, contrôles et récapitulatif.*

![Historique](captures/04-historique.png)
*Historique du mois par service, avec l'export Excel du mois.*

## Fonctionnalités

- **Fiche quotidienne par service** : équipes de raccordement, de déploiement ou de dérangement, bénéficiaires, poteaux et autres dépenses.
- **Équipes permanentes** enregistrées une fois : le téléphone, la fonction et le montant de chaque membre se remplissent seuls.
- **Brouillon puis soumission** au responsable de la situation.
- **Consolidation** des deux services, avec des contrôles : doublons, montants manquants, fiches non soumises.
- **Export Excel au format officiel** (en-tête, cadres et signatures), fiches et récapitulatif en PDF.
- **Historique** : totaux du mois, détail par catégorie de dépense, suivi d'un technicien.
- **Comptes et rôles** : administrateur, agent, chef de service Backbone, chef de service FTTH.

## Technologies

Interface en une seule page HTML, CSS et JavaScript, avec SheetJS, JSZip et jsPDF pour les fichiers Excel et PDF. Serveur Python (Flask) et SQLite pour partager les données entre collègues. Tests automatisés avec Node.js.
