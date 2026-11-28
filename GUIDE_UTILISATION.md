# Manuel d'utilisation — WebStrength

PWA de préparation physique neuro-symbolique (**PPG & isoinertiel kBox**) avec télémétrie **Intervals.icu** conçue pour fonctionner 100 % hors-ligne au garage.

---

## 1. Rôle de l'application

WebStrength prescrit, chronomètre et quantifie vos séances de force (kBox, haltères, barre, kettlebell, élastiques, roue abdo, poids de corps) en croisant votre charge vélo, votre récupération neuromusculaire et vos contraintes lombaires pour protéger vos sorties clés.

---

## 2. Démarrage rapide (3 étapes)

1. **Configurer le Coffre-Fort (`⚙️`)** :
   - Renseignez `INTERVALS_ATHLETE_ID`, `INTERVALS_API_KEY`, `GEMINI_API_KEY` (optionnelle) et `LLM_MODEL` (bouton `↻ Modèles` pour actualiser la liste).
   - Cliquez sur **Vérifier / Créer les 3 Custom Fields Intervals.icu** (`EccentricStrainIndex`, `PpgEffectiveTut`, `StrengthCompliancePct`), puis validez avec **🧪 Envoyer une séance test sur Intervals.icu**.
2. **Étape 1 / 3 — Contexte Physiologique & Gatekeeper** :
   - Contrôlez les 4 cartes de contexte (**HRV J0 vs 7j**, **PVT & Handgrip G/D**, **Vélo veille & Load 7j**, **Dernier Excentrique / N-1**).
   - Ajustez si nécessaire la **Readiness du Jour** (`OPTIMAL` 0.075 / `MODERATE` max 0.050 / `COMPROMISED`), activez **Raideur Lombaire** si besoin et cochez votre matériel disponible (`Complet`, `Sans kBox`, `Élast. + PDC`, `PDC seul` ou puces individuelles).
   - Touchez un mode **Charge Vélo de Demain** (`🟢 GREEN`, `🟠 ORANGE`, `🔴 RED`), ou utilisez **✏️ Construire une Séance Libre**, **📥 Importer un Markdown** ou **📚 Catalogue (60)**.
3. **Étape 2 / 3 — Exécution & Validation Tactile** :
   - Pilotez le **Chrono Séance** et le minuteur **Repos** (`Auto 2m30 / 1m30` : 150 s sur kBox ≥ 0.050 kg·m² pour recharger l'ATP-PCr/SNC, 60–90 s sur gainage/haltères).
   - Validez vos séries, puis renseignez les paramètres globaux : **Intention Excentrique (`k_ecc`)** (`1.0` Fluide / `1.3` Contrôlé / `1.7` Agressif Tardif), **RIR Moyen** (`0-1` / `2` / `3` / `4+`), **sRPE Global (1–10)**, **Durée Totale** et **Note Rapide** (ou dictée vocale `🎙️`).
   - Surveillez la barre sticky en bas (`Load`, `Strain Ecc`, `TUT`, `Compliance`) puis cliquez sur **Valider & Push Intervals.icu**.
4. **Étape 3 / 3 — Confirmation & Télémétrie** :
   - Vérifiez le bilan final et l'aperçu Markdown `[TELEMETRY_JSON]`, copiez si besoin, ou lancez une **Nouvelle Séance**.

---

## 3. Règles symboliques et onglets

- **Règle 1 (Fenêtre Excentrique < 36h / Gate 🔴 RED)** : si le dernier travail excentrique date de moins de 36 h ou si une séance PMA/VO₂max/Course est prévue demain, l'application coupe la kBox jambes et privilégie gainage, mobilité et haut du corps.
- **Règle 2 (Raideur Lombaire / Vélo veille > 4 h)** : interdit Squat Harnais et RDL barre, remplacés par **Belt Squat** et **Hip Thrust** (0 compression L4-L5).
- **Plafonnement d'inertie kBox** : `0.075 kg·m²` autorisé uniquement si Readiness `OPTIMAL` et Gate `GREEN` ; plafonné à `0.050 kg·m²` en `MODERATE` ou Gate `ORANGE` (`k_ecc` 1.3, max 3 séries).
- **📚 Catalogue (60)** : annuaire complet avec aperçus SVG animés, recherche, filtres par catégorie et constructeur de séance intégré (*Séance (N)* + ruban de lancement).
- **Import Markdown rapide** : syntaxe hors-ligne supportée `ID_OU_NOM | Charge | SériesxReps` (ex. `KBOX_SQUAT_BELT | 0.050 | 4x8`), ou conversion intelligente via Gemini.

---

## 4. Synchronisation Drive, Intervals.icu & Coffre-fort

- **Coffre-fort unifié (`GLOBAL_ATHLETE_VAULT_V1`)** : partage vos clés et réglages localement entre WebStrength, WebBreath et PhysioPulse. Export/Import JSON disponible dans le tiroir `⚙️`.
- **Sync Google Drive (Exos perso)** : configurez `DRIVE_WEBHOOK_URL` (`/exec` Google Apps Script) et `DRIVE_WEBHOOK_SECRET` dans le coffre-fort pour envoyer vos exercices personnalisés sur Drive (**☁️ Envoyer exos sur Drive**) ou les télécharger en JSON.
- **Outbox hors-ligne** : en absence de réseau au garage, les séances validées sont mises en file d'attente (`Outbox`) et synchronisées dès le retour du réseau ou d'un clic sur la pastille **Outbox**.

---

## 5. Astuces & Assistant intégré

- **Bouton `? Aide`** (en bas à droite) : ouvre ce manuel interactif et permet de poser rapidement des questions sur l'application.
- **Bouton `✨ Gemini`** (en bas à droite) : ouvre le chat Gemini contextualisé sur votre HRV/PVT, votre matériel coché, les règles actives et votre télémétrie live (`Load`, `Strain Ecc`, `TUT`, `Compliance`).
- **Seuils Strain Ecc** : `< 80` 🟢 récupération rapide · `80–180` 🟠 surcharge contrôlée · `> 180` 🔴 stress excentrique élevé.
