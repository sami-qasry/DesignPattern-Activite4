# **Design Patterns – Exemples et Cas d’Utilisation**

Ce projet présente plusieurs **situations de conception orientée objet** avec leurs **diagrammes de classes UML** et les **design patterns** correspondants.  
Chaque exemple illustre un problème classique de conception et la solution par un pattern reconnu.

---

## **1️⃣ Figure (Cercle, Rectangle, Groupe de Figures)**

### 🔹 Pattern : **Composite**

**Objectif :**  
Traiter de manière uniforme les objets simples (Cercle, Rectangle) et les objets composés (GroupeDeFigures).

### **Diagramme UML**

pgsql
Copier le code
    ┌──────────────────┐
    │  <<abstract>>    │
    │     figure       │
    │        *         │
    └──────────────────┘
           ▲  ▲  ▲
           │  │  │
    ┌──────┴──┴──┴──────┐
    │                   │
┌─────────┐      ┌──────────────┐
│ cercle  │      │  rectangle   │
└─────────┘      └──────────────┘
                ┌──────────────────────┐
                │ groupe de figures    │
                │      (contient *)    │
                └──────────────────────┘
yaml
Copier le code

---

## **2️⃣ Plugin avec squelette d’algorithme**

### 🔹 Patterns : **Strategy**

**Objectif :**  
Permettre à l’application cliente d’instancier dynamiquement le plugin concret.

### **Diagramme UML**

pgsql
Copier le code
    ┌────────────────┐
    │    Client      │
    │ compPlugin:    │
    │   Plugin       │
    └────────────────┘
            │ 1
            ▼
    ┌────────────────────┐
    │  <<interface>>     │
    │     Plugin         │
    │ + algorithme()     │
    └────────────────────┘
       ▲        ▲
       │        │
       │        └─────────── (implémentations)
 ┌─────┴──────┐         
 │            │         
┌──────────────┐ ┌──────────────┐
│implem1 │ │implem2 │
│-algorithme() │ │-algorithme() │
└──────────────┘ └──────────────┘

yaml
Copier le code

---

## **3️⃣ Ajouter des responsabilités sans modifier le code source**

### 🔹 Pattern : **Decorator**

**Objectif :**  
Étendre les fonctionnalités d’un composant existant sans modifier son code, en l’enveloppant dans un décorateur.

### **Diagramme UML**

pgsql
Copier le code
┌──────────────────┐         ┌──────────────────┐
│  <<abstract>>    │         │  <<abstract>>    │
│    Composant     │◄────────│   Décorateur     │
│                  │         │                  │
│-traitement()     │         │-composant:       │
└──────────────────┘         │ Composant        │
       ▲                      │-traitement()     │
       │                      └──────────────────┘
       │                             ▲
       │                             │
┌──────┴──────────┐          ┌──────┴──────────┐
│                 │          │                 │
┌─────────────┐ ┌──────────────┐ ┌──────────────────┐
│ComposantConcret│ │DécoratorConcret│ │
└─────────────┘ └──────────────────┘ (Autres décorateurs)
-traitement()

yaml
Copier le code

---

## **4️⃣ Notification des objets lorsque le score du joueur change**

### 🔹 Pattern : **Observer**

**Objectif :**  
Informer automatiquement les objets observateurs (Caméra, Couloir, Gardien) lorsque l’état du joueur change, sans couplage fort.

### **Diagramme UML**

pgsql
Copier le code
┌──────────────────────┐           ┌──────────────────┐
│ <<interface>>        │           │<<interface>>     │
│    Personnage        │  1    *  │   Observateur    │
│                      │◄─────────│                  │
│ +add()               │           │ +update(score)   │
│ +remove()            │           └──────────────────┘
│ +notifier()          │                    ▲
└──────────────────────┘                    │
                               ┌────────────┼─────────────┐
        ┌─────────────┐        │            │             │
        │   Joueur    │    ┌──────────┐ ┌────────┐  ┌────────────┐
        │             │    │ Couloir  │ │ Camera │  │  Gardien   │
        │ +score:int  │    │          │ │        │  │            │
        │ +obs: List  │    │+update() │ │+update()│ │+update()   │
        │             │    └──────────┘ └────────┘  └────────────┘
        │+setScore()  │
        │+notifier()  │
        └─────────────┘
yaml
Copier le code

---

## **5️⃣ Framework de Traitement d’Images – Design Patterns (Strategy, Adapter, Template Method)**

**Objectif :**  
Développer un **framework extensible** pour effectuer des **traitements sur une image** représentée par `int[] data`.

### **Opérations principales :**

- **Filtrage** : `public int[] filter(int[] data)`  
- **Compression** : `public int[] compresser(int[] data)`

---

### **Patterns Utilisés**

1️⃣ **Strategy Pattern** – pour le filtrage  
> Permet de changer dynamiquement l’algorithme de filtrage sans modifier le framework.

2️⃣ **Adapter Pattern** – compatibilité avec une ancienne implémentation  
> Intègre une ancienne méthode incompatible sans toucher le code existant.

3️⃣ **Template Method Pattern** – pour la compression  
> Définit le squelette de l’algorithme, laissant les sous-classes implémenter les étapes spécifiques.

---

### **Diagramme UML Complet**

pgsql
Copier le code
┌──────────────────────────┐
│   ImageFramework         │
│ -filterimp:IFilter       │
│ -compresseur:Compresseur │
│                          │
│ +filter()                │
│ +compresser()            │
└──────────────────────────┘
       │ 1            │ 1
       ▼              ▼
┌────────────────┐   ┌──────────────────────┐
│<<interface>>   │   │  <<abstract>>        │
│   IFilter      │   │   Compresseur        │
│                │   │                      │
│+filter(int[])  │   │+int[] compress       │
└────────────────┘   │  (int[] data)        │
       ▲              └──────────────────────┘
       │                     ▲
       │                     │
┌──────┴──────────┐         │
│                 │         │
┌─────────────┐ ┌──────────┐ ┌─────────────┐
│FiltreImpl1 │ │Adapter │ │ZipCompressor│
│+filter() │ │+filter() │ │+compress() │
└─────────────┘ └──────────┘ └─────────────┘
│
▼ (adapte)
┌──────────────────────┐
│IFilterAncienne │
│+appliquerFiltre() │
└──────────────────────┘
▲
│
┌───────────────────────┐
│ ImplNonStandard │
│+appliquerFiltre() │
└───────────────────────┘

yaml
Copier le code

---

**Résumé :**  
Ce projet illustre les **patterns Composite, Strategy, Decorator, Observer, Adapter et Template Method**, avec **diagrammes UML clairs** et **applications concrètes**, servant de guide pédagogique pour la conception orientée objet avancée.
