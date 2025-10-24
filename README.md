# 📊 OBV-MACD Pressure Analyzer (OMPA)

## 🎯 Description

L'**OBV-MACD Pressure Analyzer (OMPA)** est un indicateur technique avancé développé en Pine Script™ v6 qui analyse la relation entre le momentum du prix (MACD) et la pression du volume (OBV). Il identifie les zones critiques où ces deux forces sont en alignement ou en divergence pour anticiper les mouvements de marché.

## 🧠 Principe de fonctionnement

### Synchronisation vs Divergence
- **🔄 Alignement** : Quand MACD et OBV évoluent dans la même direction → **Tendance solide**
- **⚠️ Divergence** : Quand ils évoluent en sens opposé → **Affaiblissement ou préparation de retournement**

### Zones de pression
- **🟢 Pressure > 0.5** : Domination acheteuse forte
- **🔴 Pressure < -0.5** : Domination vendeuse forte  
- **⚪ Pressure [-0.2, 0.2]** : Zone neutre d'équilibre

## ⚙️ Structure technique

### MACD (Moving Average Convergence Divergence)
- **Fast Length** : 12 périodes (EMA rapide)
- **Slow Length** : 26 périodes (EMA lente)
- **Signal Length** : 9 périodes (EMA du signal)
- **Formule** : `MACD_line = EMA(close, 12) - EMA(close, 26)`

### OBV (On-Balance Volume)
- **Calcul** : `OBV = cum(sign(change(close)) * volume)`
- **Lissage** : SMA sur 20 périodes par défaut
- **Normalisation** : Sur les 100 dernières barres (entre -1 et +1)

### Pression combinée
- **Formule** : `Pressure = MACD_normalized - OBV_normalized`
- **Interprétation** : Mesure l'écart entre momentum prix et volume

## 📊 Affichage visuel

L'indicateur s'affiche dans un **panneau séparé** avec :

1. **Histogramme coloré** représentant la pression combinée
2. **Courbe bleue** : MACD normalisé
3. **Courbe orange** : OBV normalisé
4. **Zone neutre grisée** entre -0.2 et +0.2
5. **Lignes de seuil** pour les zones de domination
6. **Tableau informatif** avec les valeurs actuelles

### Palette de couleurs
- 🟢 **Vert** : `rgba(0,255,120,70)` - Pression acheteuse
- 🔴 **Rouge** : `rgba(255,80,80,70)` - Pression vendeuse
- ⚪ **Gris** : `rgba(180,180,180,40)` - Zone neutre
- 🔵 **Bleu** : Courbe MACD
- 🟠 **Orange** : Courbe OBV

## ⚙️ Paramètres personnalisables

### 📈 MACD Settings
- **MACD Fast Length** : 12 (par défaut)
- **MACD Slow Length** : 26 (par défaut)
- **MACD Signal Length** : 9 (par défaut)

### 📊 OBV Settings
- **OBV Smoothing Period** : 20 (par défaut)
- **Normalization Period** : 100 (par défaut)

### ⚖️ Pressure Thresholds
- **Buyer Pressure Threshold** : 0.5 (par défaut)
- **Seller Pressure Threshold** : -0.5 (par défaut)

### 🎨 Visual Settings
- **Show Neutral Zone** : Affichage de la zone neutre
- **Enable Alerts** : Activation des alertes

## 🔔 Système d'alertes

L'indicateur génère des alertes automatiques :

- **📈 "Pression acheteuse forte détectée"** : Quand Pressure > Seuil Acheteur
- **📉 "Pression vendeuse forte détectée"** : Quand Pressure < Seuil Vendeur

## 🚀 Installation et utilisation

### Installation
1. Ouvrir TradingView
2. Aller dans l'éditeur Pine Script
3. Copier-coller le code de `OBV-MACD_Pressure_Analyzer.pine`
4. Sauvegarder et ajouter au graphique

### Utilisation recommandée
1. **Confirmation de tendance** : Rechercher l'alignement MACD/OBV
2. **Détection de divergences** : Surveiller les écarts croissants
3. **Points d'entrée** : Utiliser les seuils de pression comme signaux
4. **Gestion du risque** : Éviter les trades en zone neutre

## 📈 Exemples d'interprétation

### Scénarios bullish 🟢
- MACD > 0 ET OBV > 0 ET Pressure > 0.5
- → **Signal d'achat fort** avec confirmation volume

### Scénarios bearish 🔴
- MACD < 0 ET OBV < 0 ET Pressure < -0.5
- → **Signal de vente fort** avec confirmation volume

### Signaux de divergence ⚠️
- MACD hausse mais OBV baisse (ou inverse)
- → **Attention** : Possible retournement à venir

## 🔧 Optimisation

### Ajustements recommandés selon les marchés
- **Crypto** : Réduire les périodes (Fast=8, Slow=21)
- **Forex** : Paramètres par défaut optimaux
- **Actions** : Augmenter le lissage OBV (30-50)

### Timeframes recommandés
- **Scalping** : 1m, 5m
- **Day Trading** : 15m, 1h
- **Swing Trading** : 4h, 1D

## ⚠️ Limitations et précautions

1. **Faux signaux** : Possible en marché sideways
2. **Latence** : Les moyennes mobiles ont un retard naturel
3. **Volume requis** : L'OBV nécessite un volume significatif
4. **Confirmation** : Toujours combiner avec d'autres analyses

## 📝 Notes techniques

- **Version** : Pine Script™ v6
- **Overlay** : false (panneau séparé obligatoire)
- **Performance** : Optimisé pour tous les timeframes
- **Compatibilité** : TradingView Premium/Pro recommandé pour les alertes

---

*Cet indicateur analyse la synchronisation entre le momentum du prix (MACD) et la pression du volume (OBV). Il met en évidence les déséquilibres cachés du marché (ex. : prix fort sans volume, volume fort avant un rebond).*

**⚡ Développé avec Pine Script™ v6 - Design harmonieux et lisible**