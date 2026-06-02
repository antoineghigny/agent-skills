---
name: build-client-site
description: |
  Génère le site complet d'un client à partir du résultat Gemini Canvas.
  Utilise ce skill APRÈS avoir généré le mockup dans Gemini Canvas.
  Tu passes le résultat du canvas (code React/lien) + le slug du lead.
  Le skill déploie le mockup sur antoineghigny.be, génère le devis PDF,
  prépare l'email de proposition, et affiche les infos Accountable.
  À utiliser quand le user dit: "j'ai le canvas", "le mockup est prêt",
  "déploie le site", "prépare le devis", "envoie la proposition".
metadata:
  version: 2.0.0
---

# SKILL — Build Client Site

> Charge ce skill APRÈS avoir généré le mockup dans Gemini Canvas.
> Tu passes le résultat du canvas (lien/code) + le slug du lead.
> Le skill déploie le mockup sur antoineghigny.be, génère le devis PDF,
> prépare l'email de proposition, et affiche les infos Accountable.
>
> RÉFÉRENCE : Voir https://antoineghigny.be/fr/mockup/elie-yoka pour
> un exemple de mockup déployé.

## 1. Contexte Antoine Ghigny

Développeur web indépendant basé à Nivelles (Belgique).
Stack : Next.js App Router + Tailwind CSS + Sanity CMS + Vercel.
Clients : PME locales du Brabant Wallon.
Domaines : achetés sur le compte OVH Antoine, refacturés au client.

### Process légal belge (obligatoire)
1. **Devis** signé par le client → valeur contractuelle
2. **Facture d'acompte** (50%) générée dans Accountable → client paie sur facture
3. **Facture de solde** (50%) à la livraison → client paie sur facture

Accountable s'occupe de : TVA, BCE, format légal, numérotation, archivage.

### Pricing
- **Basic** (1-3 pages) : 1 000 € (basic), 1 500 € (standard), 2 000 € (complexe)
- **Domaine .be** : 15 €/an — **Maintenance mensuelle** : 59 €/mois
- Paiement : 50% acompte sur facture, 50% solde à la mise en ligne

---

## 2. Sources à lire

| Source | Chemin | Pourquoi |
|--------|--------|----------|
| Issue GitHub | Issue créée par la pipeline | Lead info, crawl, échange |
| `briefs/{slug}/` | Dossier briefs du lead | Images crawlées, bundle.md, analysis.json |
| Canvas result | Passé en argument | Le mockup généré par Gemini Canvas |
| `data/pricing-tiers.ts` | Fichier de prix | Config pricing |
| `scripts/templates/devis.html` | Template devis | Pour générer le devis PDF |

---

## 3. ⚠️ RÈGLES STRICTES

- **Jamais de prix inventés** — utilise les prix du contexte section 1
- **Jamais de faux témoignages** — si pas de témoignages dans le crawl → omettre
- **Jamais de faux clients / projets**
- **Jamais de faux numéros, adresses, emails**
- **Jamais de stock photos / Unsplash** — utiliser les photos du crawl
- **Jamais de découpages/maquettes volés**

---

## 4. Étapes à exécuter (dans l'ordre)

### Étape 1 : Déployer le mockup sur antoineghigny.be

1. Prendre le résultat de Gemini Canvas (le code React généré)
2. Créer un dossier `mockups/{slug}/` dans le repo `antoineghigny-digital`
3. Y placer le mockup (composant React, page entière, etc.)
4. Commit + push → Vercel rebuild automatiquement
5. URL finale : `https://antoineghigny.be/fr/mockup/{slug}/`

**Exemple existant :** `https://antoineghigny.be/fr/mockup/elie-yoka/`

**Si le canvas a généré un site incomplet** (ce qui est fréquent) :
- Conserver la structure du canvas (navbar, footer, pages existantes)
- Compléter les pages manquantes en utilisant le `analysis.json` dans `briefs/{slug}/`
- Le `analysis.json` contient : services reformulés, FAQ complète, blog, photos
- Ajouter le contenu manquant en RESPECTANT le design system du canvas (couleurs, fonts, espacements)

### Étape 2 : Générer le devis PDF

1. Lire `data/pricing-tiers.ts` pour les prix
2. Lire `analysis.json` dans `briefs/{slug}/` pour le plan d'architecture
3. Lire `scripts/templates/devis.html` pour le template
4. Remplir le template avec les données du lead
5. Playwright → PDF
6. Sauvegarder dans `briefs/{slug}/devis-{numero}.pdf`

### Étape 3 : Afficher l'email de proposition

```
Objet : [Nom] — maquette + proposition

Bonjour [Prénom],

Votre site est prêt à voir le jour.

🔗 Voir le mockup en ligne :
https://antoineghigny.be/fr/mockup/{slug}/

Le devis détaillé est en pièce jointe.

Résumé :
   Site sur mesure (Next.js + Sanity CMS)
   Domaine .be + hébergement 1 an inclus
   Prix : [PRIX]€ ([DEPOSIT]€ maintenant, [SOLDE]€ à la mise en ligne)
   Délai : 2-3 semaines

Pour lancer le projet :
   1. Je vous envoie la facture d'acompte de [DEPOSIT]€ par email
   2. Vous la réglez par virement
   3. Je commence dès réception du paiement

Des questions ? Répondez à cet email ou appelez-moi.

Antoine Ghigny
BCE : BEXXXXXXX
```

### Étape 4 : Afficher les infos Accountable

```
FACTURE D'ACOMPTE (50%) :
  Client : [Nom légal de l'entreprise ou nom/prénom]
  Adresse client : [si connue]
  Email client : [email]
  Montant HT : [DEPOSIT]€
  TVA : non applicable, art. 44 (ou 21% si assujetti)
  Montant TTC : [DEPOSIT]€
  Description : "Acompte 50% — conception site web — [Nom du projet]"
  Réf devis : [NUMERO_DEVIS]
```

⚠️ **Ne pas écrire "Virez X€ sur BEXX" dans l'email** — le client paie sur facture, pas sur un email.

---

## 5. Checklist de vérification

☐ Le mockup est en ligne sur `antoineghigny.be/fr/mockup/{slug}/`
☐ Les images utilisées sont les vraies images du crawl
☐ Aucun prix, témoignage, date, numéro inventé
☐ Devis PDF généré avec les bons prix
☐ Email prêt — attend validation manuelle d'Antoine

---

## 6. Format de sortie

```
✅ Mockup déployé : https://antoineghigny.be/fr/mockup/{slug}/
✅ Site complété avec le contenu du crawl
✅ Devis : briefs/{slug}/devis-XXXX.pdf
📧 Email prêt (voir section 4)
📄 Accountable : acompte {DEPOSIT}€
⏳ Reste à faire :
   □ Antoine vérifie le mockup en ligne
   □ Antoine vérifie le devis PDF
   □ Antoine envoie l'email manuellement
   □ Client paie → onboarding
```
