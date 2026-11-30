# Lab Accessibilite - M2 Cyber

## 1. Périmètre

L'application **PokéQuiz** est une application multiplateforme développée avec **Compose Multiplatform**, ciblant deux environnements principaux :
1. **Android (`:androidApp`)** : Application mobile tactile.
2. **Desktop JVM (`:desktopApp`)** : Application de bureau (Windows, macOS, Linux) contrôlée au clavier et à la souris.

L'objectif de cette analyse est d'évaluer l'accessibilité globale de PokéQuiz sur l'ensemble du parcours utilisateur (Écran d'accueil, Quiz & Questions, Révélation de la réponse, Saisie du pseudo, Pokédex et Classement) afin d'identifier les anomalies d'accessibilité et d'établir une liste de suggestions permettant d'améliorer son accessibilité.

# 2. Analyse par Typologie de Handicaps & Adaptations

L'accessibilité numérique consiste à lever les barrières d'accès aux technologies pour permettre à chacun d'interagir en toute autonomie avec l'application PokéQuiz. Cette section évalue le comportement de l'application face aux quatre grandes catégories de handicaps définies dans le cours.


## 2.1 Handicap Visuel (Non-voyants & Malvoyants)

Les personnes atteintes de déficience visuelle rencontrent des obstacles majeurs lorsque les interfaces manquent de structure sémantique ou d'alternatives textuelles. Les personnes non-voyantes s'appuient intégralement sur des lecteurs d'écran comme **TalkBack** (sur Android) ou **VoiceOver** (sur macOS) qui vocalisent les éléments affichés. Les personnes malvoyantes ont quant à elles besoin de ratios de contraste élevés entre le texte et l'arrière-plan, ainsi que de la possibilité d'agrandir la taille des polices de caractères sans détériorer la mise en page.

Dans l'application, plusieurs anomalies critiques entravent l'expérience des utilisateurs déficients visuels :

* **Alternatives textuelles inintelligibles ou absentes** : Dans le composant `PokemonImage.kt`, lorsque l'image d'un Pokémon est masquée pendant une question de quiz, sa description alternative prend pour valeur l'URL HTTP brute de l'image (par exemple `https://raw.githubusercontent.com/.../25.png`). Au lieu d'annoncer *"Image d'un Pokémon mystère"*, le lecteur d'écran énonce l'intégralité de l'adresse web caractère par caractère. Une fois le Pokémon révélé, l'image utilise la description générique *"Illustration du Pokémon"*, omettant de prononcer son nom (par exemple *"Pikachu"*).
* **Masquage sémantique destructeur dans le Pokédex** : Au sein de `PokedexScreen.kt`, les cartes affichant les Pokémon utilisent le modificateur `clearAndSetSemantics { contentDescription = "carte" }`. Cette instruction efface totalement les nœuds enfants de l'arbre sémantique. Par conséquent, le numéro du Pokémon (ex: `#025`) et son nom (ex: `"Pikachu"`) sont masqués, et TalkBack se contente de lire la mention *"carte, bouton"* pour chaque élément de la grille.
* **Annulation de la synthèse vocale sur les résultats** : Sur l'écran de révélation (`RevealContent.kt`), le composant affichant le texte *"Bonne réponse !"* ou *"Mauvaise réponse !"* est affublé d'un modificateur `clearAndSetSemantics {}` vide. Le lecteur d'écran saute complètement cette information essentielle et l'utilisateur n'entend aucun retour vocal lui indiquant s'il a réussi ou échoué.
* **Problèmes de contraste de couleurs** : La bannière de bonne réponse utilise un fond vert clair (`#8BD48F`) assorti d'un texte blanc (`#FFFFFF`). Le ratio de contraste mesuré est de **1,76:1**, ce qui est très inférieur au seuil minimal de 4,5:1 exigé. Le texte devient presque invisible pour un utilisateur ayant une baisse d'acuité visuelle.


## 2.2 Handicap Moteur (Mobilité & Motricité)

Le handicap moteur regroupe les atteintes de la motricité fine, les tremblements, les paralysies ou les situations où l'utilisateur ne peut pas utiliser ses deux mains. Ces utilisateurs s'appuient sur des technologies d'assistance comme l'accès par commutateur (**Switch Access**), le contrôle vocal (**Voice Access**) ou la navigation 100% au clavier. Pour eux, chaque composant interactif doit posséder une zone de ciblage suffisamment large (au minimum **48×48 dp** sur mobile et **44×44 pixels** sur ordinateur) et être correctement relié à son libellé.

L'évaluation de PokéQuiz révèle des manquements importants en matière d'ergonomie motrice :

* **Zones cliquables extrêmement réduites** : Dans l'écran d'accueil (`HomeScreen.kt`), l'interrupteur du mode silhouette déactive explicitement la protection système via l'instruction `CompositionLocalProvider(LocalMinimumInteractiveComponentSize provides 0.dp)` et réduit la taille du `Switch` à seulement **26×16 dp**. Il est presque impossible d'appuyer dessus avec précision. De plus, le texte *"Mode expert : silhouette"* placé à côté n'est pas cliquable : toucher le texte ne bascule pas le Switch, contraignant l'utilisateur à viser le minuscule composant graphique.
* **Boutons interactifs sous-dimensionnés** : Le bouton de retour situé dans la barre supérieure (`App.kt`) est constitué d'un simple texte `"←"` mesurant **20×20 dp**, bien en deçà des 48×48 dp requis. De même, les boutons textuels *"Classement"* sur l'accueil et *"Indice"* pendant le quiz possèdent des paddings très faibles (2 à 4 dp), rendant la sélection tactile ou le ciblage vocal très imprécis.

## 2.3 Handicap Cognitif & Bonnes Pratiques UX

Le handicap cognitif concerne les personnes présentant des troubles de l'attention, de la mémoire, de la dyslexie ou des difficultés d'apprentissage. Ces utilisateurs ont besoin d'interfaces simples, prévisibles et d'une typographie lisible. Des messages clairs, un guidage pas-à-pas et l'anticipation des erreurs de saisie réduisent la charge mentale et évitent la frustration ou l'abandon.

L'application PokéQuiz présente des choix de design qui complexifient la compréhension :

* **Lisibilité et chevauchement lors de l'agrandissement du texte (*Big Font*)** : L'utilisation de la police d'écriture pixelisée *"Press Start 2P"* sur l'ensemble des titres génère une grande fatigue visuelle. Lors des tests d'agrandissement de la taille de police au niveau système (taille > 100%), les caractères de la police Arcade se chevauchent verticalement. Le texte devient difficile à déchiffrer pour un utilisateur dyslexique, et les outils d'OCR ou de lecture automatique échouent à reconnaître les mots (par exemple, *"Quel est ce"* devient *"Guel est Ce"* ou *"Due l est ce"*).
* **Manque d'anticipation dans les formulaires** : Lors de la saisie du pseudo à la fin d'une partie (`EnterPseudoContent.kt`), l'interface n'informe pas l'utilisateur à l'avance de la limite maximale de caractères. De plus, le champ de saisie de réponse du quiz (`QuestionContent.kt`) utilise uniquement un texte d'exemple (*placeholder*) qui disparaît dès la saisie, plutôt qu'un véritable libellé (*label*) persistant.


## 2.4 Handicap Auditif & Choix d'Interface

Le handicap auditif touche les personnes sourdes et malentendantes. Sur mobile, l'accessibilité auditive est fortement liée aux habitudes globales des utilisateurs : environ 85% des vidéos et contenus sont visionnés sans le son. Une application accessible ne doit donc jamais transmettre une information critique (comme l'écoulement du temps ou la validation d'une réponse) uniquement par le biais d'un signal sonore.

Sur ce point, l'application PokéQuiz adopte de bonnes pratiques fondamentales tout en présentant quelques limites :

* **Retours visuels et jauges de temps** : L'application s'appuie sur une interface visuelle claire. Pendant le quiz, la présence d'une jauge de progression visuelle pour le bonus temporel permet aux personnes malentendantes de suivre l'écoulement du temps sans dépendre d'un bip sonore.
* **Adaptation aux préférences d'affichage (Dark Mode)** : PokéQuiz prend en charge le mode sombre, ce qui améliore le confort visuel. Cependant, certains éléments de texte secondaires (comme les en-têtes du tableau de classement dans `LeaderboardScreen.kt`) utilisent des teintes grises trop sombres (`onSurfaceVariant`), ce qui pose un problème de lisibilité en environnement sombre.

# 3. Plan d'Action & Exemples de Code Correctifs (Kotlin / Jetpack Compose)

Cette section présente les correctifs de code prêts à l'emploi pour remédier aux principales anomalies d'accessibilité identifiées dans PokéQuiz, en appliquant les bonnes pratiques Jetpack Compose.



## 3.1 Correction du Bouton de Retour et des Zones Tactiles (`App.kt`)

### Problème :
Le bouton de retour utilise un simple composable `Text("←")` de **20×20 dp** sans rôle ni description sémantique.

### Solution :
Remplacer par un composable `IconButton` natif Material 3 qui garantit une zone tactile minimale de **48×48 dp** et fournit une description explicite aux lecteurs d'écran.

```kotlin
// AVANT (Problème de zone tactile 20dp et d'absence de description)
Text(
    text = "←",
    modifier = Modifier.size(20.dp).clickable { goBack() },
)

// APRÈS (Zone 48x48dp conforme, rôle de bouton et étiquette sémantique)
IconButton(
    onClick = goBack,
    modifier = Modifier.minimumInteractiveComponentSize(),
) {
    Icon(
        imageVector = Icons.AutoMirrored.Filled.ArrowBack,
        contentDescription = stringResource(Res.string.back), // "Retour"
    )
}
```



## 3.2 Correction des Descriptions d'Images (`PokemonImage.kt`)

### Problème :
L'URL HTTP brute est lue par TalkBack lorsque le Pokémon est mystère, et le nom du Pokémon n'est jamais énoncé une fois révélé. De plus, une `Box` cliquable vide entoure l'image.

### Solution :
Fournir une description sémantique claire selon l'état du jeu et supprimer le modificateur `.clickable {}` inutile.

```kotlin
// AVANT (URL brute lue et description générique)
Box(modifier.clickable {}) {
    AsyncImage(
        model = url,
        contentDescription = if (grayscale) url else stringResource(Res.string.pokemon_artwork),
        // ...
    )
}

// APRÈS (Description sémantique adaptée et suppression du clic vide)
val imageDescription = when {
    silhouette || grayscale -> stringResource(Res.string.mystery_pokemon) // "Pokémon mystère"
    else -> stringResource(Res.string.pokemon_artwork_with_name, pokemonName) // "Illustration de Pikachu"
}

AsyncImage(
    model = url,
    contentDescription = imageDescription,
    colorFilter = when {
        silhouette -> ColorFilter.tint(MaterialTheme.colorScheme.onSurface, BlendMode.SrcIn)
        saturation < 1f -> ColorFilter.colorMatrix(ColorMatrix().apply { setToSaturation(saturation) })
        else -> null
    },
    contentScale = ContentScale.Fit,
    modifier = modifier.fillMaxSize(),
)
```



## 3.3 Restauration de l'Arbre Sémantique des Cartes Pokédex (`PokedexScreen.kt`)

### Problème :
L'instruction `clearAndSetSemantics { contentDescription = "carte" }` supprime le nom et le numéro du Pokémon pour TalkBack.

### Solution :
Utiliser `semantics(mergeDescendants = true) {}` pour regrouper les informations de la carte en une seule annonce vocale fluide (ex: *"Carte, numéro 25, Pikachu"*).

```kotlin
// AVANT (Sémantique des enfants détruite)
ElevatedCard(
    onClick = onClick,
    modifier = Modifier.fillMaxWidth().clearAndSetSemantics { contentDescription = "carte" },
) { ... }

// APRÈS (Fusion sémantique des enfants pour une lecture vocale complète)
ElevatedCard(
    onClick = onClick,
    modifier = Modifier
        .fillMaxWidth()
        .semantics(mergeDescendants = true) {
            // Le lecteur d'écran lira le numéro et le nom dans un seul bloc vocal
        },
) {
    Column(Modifier.padding(12.dp)) {
        PokemonImage(url = pokemon.imageUrl, grayscale = false)
        Text(text = stringResource(Res.string.pokemon_number, pokemon.id))
        Text(text = pokemon.name)
    }
}
```



## 3.4 Correction du Switch et de sa Zone Cliquable (`HomeScreen.kt`)

### Problème :
Le `Switch` a sa zone tactile réduite à **26×16 dp** et le texte voisin n'est pas cliquable.

### Solution :
Supprimer la neutralisation de taille tactile et rendre l'ensemble de la ligne (`Row`) cliquable avec le rôle sémantique `Role.Switch`.

```kotlin
// AVANT (Switch réduit à 26x16dp, texte non cliquable)
Row(modifier = Modifier.widthIn(min = 240.dp)) {
    CompositionLocalProvider(LocalMinimumInteractiveComponentSize provides 0.dp) {
        Switch(
            checked = silhouette,
            onCheckedChange = onSilhouetteChange,
            modifier = Modifier.requiredSize(width = 26.dp, height = 16.dp),
        )
    }
    Text(stringResource(Res.string.home_silhouette))
}

// APRÈS (Toute la rangée est cliquable avec zone 48dp et rôle Switch)
Row(
    modifier = Modifier
        .widthIn(min = 240.dp)
        .toggleable(
            value = silhouette,
            onValueChange = onSilhouetteChange,
            role = Role.Switch,
        )
        .padding(vertical = 8.dp),
    verticalAlignment = Alignment.CenterHorizontally,
    horizontalArrangement = Arrangement.spacedBy(12.dp),
) {
    Switch(
        checked = silhouette,
        onCheckedChange = null, // Géré par le Modifier.toggleable parent
    )
    Text(
        text = stringResource(Res.string.home_silhouette),
        style = MaterialTheme.typography.bodyLarge,
    )
}
```

## 3.5 Restauration du Texte de Révélation & Correction du Contraste (`RevealContent.kt` & `PokeQuizTheme.kt`)

### Problème :
`clearAndSetSemantics {}` empêche TalkBack d'annoncer si la réponse est bonne ou mauvaise, et le contraste du vert clair avec le texte blanc est insuffisant (ratio 1.76:1).

### Solution :
Retirer le masquage sémantique et adopter une couleur avec un contraste conforme (> 4.5:1).

```kotlin
// Dans [PokeQuizTheme.kt](file:///Users/nebulo/Documents/Cours/M2_Cyber/Mobile/shared/src/commonMain/kotlin/fr/m2/pokequiz/ui/theme/PokeQuizTheme.kt) : Ajustement de la couleur pour respecter le ratio 4.5:1
object QuizColors {
    val Correct = Color(0xFF1E6B23) // Vert foncé accessible (contraste > 4.5:1 avec le blanc)
    val Wrong = Color(0xFFC62828)   // Rouge accessible
}

// Dans [RevealContent.kt](file:///Users/nebulo/Documents/Cours/M2_Cyber/Mobile/shared/src/commonMain/kotlin/fr/m2/pokequiz/ui/quiz/RevealContent.kt)
// AVANT (Résultat masqué aux lecteurs d'écran)
Surface(color = feedbackColor, contentColor = Color.White) {
    Text(
        text = stringResource(if (result.correct) Res.string.reveal_correct else Res.string.reveal_wrong),
        modifier = Modifier.clearAndSetSemantics {}, // <-- MASQUAGE À SUPPRIMER
    )
}

// APRÈS (Texte annoncé vocalement et contraste lisible)
Surface(
    color = feedbackColor,
    contentColor = Color.White,
    shape = MaterialTheme.shapes.medium,
) {
    Text(
        text = stringResource(if (result.correct) Res.string.reveal_correct else Res.string.reveal_wrong),
        style = MaterialTheme.typography.headlineSmall,
        modifier = Modifier.padding(horizontal = 24.dp, vertical = 12.dp),
    )
}
```