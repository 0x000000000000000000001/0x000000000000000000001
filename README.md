🇬🇧 *Looking for the English version? [Click here](./README.en.md)*

✍️ *J'ai rédigé [la version d'origine de ce profil](https://github.com/0x000000000000000000001/0x000000000000000000001/blob/6e5c9041c8362f99d65b59ed762c6657fd553425/README.md) moi-même, sans IA. Je pense ce que j'écris.*

💻 *Je suis actuellement ouvert aux propositions d'entreprise (cofondation, CDI, freelance...)*

⚙️ *Je développe [gopurs](https://github.com/0x000000000000000000001/gopurs) et [purust](https://github.com/0x000000000000000000001/purust) pour compiler du PureScript en Go et en Rust. Avec [typurs](https://github.com/0x000000000000000000001/typurs), je mets cette idée à l'épreuve sur le compilateur TypeScript. Votre aide est bienvenue.*

---

# 👋 Bonjour bonjour !

Je suis ingénieur/architecte logiciel/web, focalisé sur l'utilisation de la **programmation fonctionnelle pure** (FP), pour déjouer les **contraintes du monde réel**,  **exprimer un métier** avec un **haut degré de précision**, et concevoir des systèmes qui structurent suffisamment l'**espace de recherche** pour que les humains comme les IA convergent naturellement vers les bonnes solutions. Dit comme cela, cela peut légitimement sonner comme de simples formules magiques ou générales, mais je souhaite par ce profil indiquer pourquoi, et comment.

J'ai d'abord accumulé de l'expérience via le prisme de la programmation orientée-objet (OOP), avec des langages courants comme C/C++, PHP, TypeScript (et leurs frameworks : Symfony, Next, Nest, etc.)... mais j'ai toujours gardé une main sur la FP en parallèle. Avec les années, j'ai fini par rencontrer un certain nombre de [limites fondamentales](https://www.youtube.com/watch?v=wo84LFzx5nI) en OOP, indépendantes de ma volonté. Elles m'ont poussé à tourner la page, et à sacrifier une partie de mes connaissances, afin de me projeter vers l'un des [mouvements tectoniques](https://youtu.be/QyJZzq0v7Z4?t=2191) les plus profonds de l'industrie actuelle (OOP → hybrid FP style → FP), toujours en cours (e.g. [ici](https://github.com/IBM/fp-go) chez IBM, [là](https://github.com/gcanti/fp-ts) grâce à Unspash, les fortes [influences](https://doc.rust-lang.org/stable/book/ch13-00-functional-features.html?utm_source=chatgpt.com) sur Rust à Mozilla avec les traits/impl/iterators/etc, ...). 

<br />
<img width="600" alt="images" src="https://github.com/user-attachments/assets/2246b10e-6d8d-449a-9307-d8b627263009" />
<br />
<br />

Pour autant, je suis très conscient des technologies encore à l'œuvre aujourd'hui dans l'industrie. C'est d'ailleurs ce qui m'a rendu _Language-Agnostic_ : ce qui compte n'est plus véritablement tel ou tel langage, en tant que tel, mais le **runtime** qu'il embarque avec lui, et que l'on peut mettre à profit. Dit autrement, je m'intéresse **tout autant** à Go, qu'à Rust, qu'à TypeScript/JavaScript, PHP, Roc, OCaml, Python... et c'est sans fin ! Chaque langage a des forces et des faiblesses : il s'agit d'activer les forces (e.g. résilience, vitesse, portabilité...) au bon moment, au bon endroit. En tant que langages **couramment** utilisés, ils ont été testés et éprouvés au contact du réel, et servent donc de plateforme parfaite pour l'exécution des programmes. Des centaines de milliers d'ingénieurs ont résolu des bugs à leur sujet. On peut donc opérer la chose suivante : écrire le code dans un autre langage, pourvu que ce dernier soit suffisamment abstrait, afin d'être complètement libres d'exprimer les idées les plus techniques et scientifiques qui soient, et ensuite, **compiler** (i.e. transformer le code) vers tous ces langages. On obtient ainsi le meilleur des deux mondes : un langage pensé pour son expressivité, donnant de profondes possibilités, couplé aux runtimes de langages de terrain, fiables et efficaces, qui exécutent les idées exprimées dans le premier.

Ma philosophie est donc **mésomorphique, hybride**, à l'image de nos écrans modernes (i.e. à cristaux liquides) : langage primaire et code **solides**, précis, structurés, concis et vérifiables (par la machine) ; mais runtime, code et langages secondaires **liquides**, flexibles et adaptables, prenant en compte les besoins, l'historique et le legs d'une entreprise.  

Scalabilité, Fiabilité, Maintenabilité. C'est sur cet alliage que mon attention s'est **polarisée** depuis plusieurs années, en concevant des systèmes qui maximisent **sans sacrifice** ces trois propriétés. Que ce soit rendre des écosystèmes modernes véritablement sécurisés et scalables, cibler des serveurs "legacy" sans sacrifier la sûreté moderne, ou pousser des bases de données relationnelles dans leurs limites physiques : mon office est de répondre très rapidement à des millions de requêtes par jour (pour les clients dans leur ensemble), sans bug (pour un client isolé), avec aisance et vélocité (pour l'équipe technique).

<br />
<img width="600" alt="strangler-fig-e1758297038747" src="https://github.com/user-attachments/assets/29ab8af8-a85a-480d-8b68-6e09aa5312b3" />
<br />
<br />

J'ajoute à cela un sujet important : le **pivot technologique (Transpilation & Strangler Fig Pattern)**. J'entends par là la capacité d'orchestrer la migration complète du code d'une entreprise (d'un écosystème/langage "legacy" vers un runtime natif ultra-performant comme Rust ou Go) sans **aucun** risque de réécriture _Big Bang_. À l'image du figuier étrangleur naturel, qui s'enroule progressivement autour d'un vieil arbre pour finir par le remplacer intégralement (sans jamais l'abattre brusquement), un langage FP bien conçu s'insère au sein de la base de code existante (via la FFI : Foreign Function Interface). Elle isole et sécurise ainsi mathématiquement la logique métier par **îlots**. Une fois le code métier assaini, le découplage est tel qu'il suffit de modifier la cible de transpilation pour **basculer** d'un environnement d'exécution à l'autre, en 10 secondes (ce moment est particulièrement gratifiant, en voici une preuve [à cet endroit](https://github.com/0x000000000000000000001/b8x.pub#-runtime-agnostic-in-the-real-world) : ici, un projet bascule d'un runtime/langage (JS) vers un autre (PHP), sans modifier la moindre ligne de code). On transfert la complexité du projet vers l'architecture de compilation, ce qui permet à l'entreprise de changer radicalement de classe de performance tout en continuant de livrer des fonctionnalités au quotidien. Les mêmes que d'habitude, mais : plus **vite**, beaucoup plus **fiable**, et beaucoup, beaucoup plus **loin**. Et bien sûr, ce qui a été fait une fois, pourra être refait 10 ans plus tard, avec un autre langage cible, mais bien plus rapidement : l'étape de l'insertion étant déjà faite, il n'y aura qu'à réécrire quelques FFIs, puis basculer. Tout simplement. Cela assure à l'entreprise une **mise à jour naturelle**, alignée **en permanence** sur les nouvelles technologies et les nouveaux standards de performance, sans sacrifier ce qu'elle sait faire de mieux : son métier, son produit propre.

Je pense fondamentalement, comme [Milewski](https://www.youtube.com/watch?v=XZl5DglVTCs), que l'avenir de la programmation réside dans la faculté d'**expression** d'idées mathématisées (invariants, effets, lois, etc.), avec des langages enracinés dans les théories modernes (e.g. Théorie des Catégories, HoTT, etc.). Comme j'ai pu l'écrire [sur mon blog](https://dev.to/0x1/zero-developers-in-2026-musk-is-right-but-wrong-1nm2), le code est de plus en plus assumé par l'IA, mais la programmation change de définition, se mathématise, et reste humaine : il s'agit de moins en moins de dire à la machine _comment_ faire, mais surtout _quoi_ faire (e.g. sous forme d'arbre décisionnel), prisant ainsi tout paradigme de programmation allant en ce sens.

Voilà pour les grandes lignes, et la trajectoire d'ensemble !

Actuellement, je cherche un ambitieux projet à **fonder** ou à **booster**, dans lequel je crois à 100%.

---

### ⭐️ Pourquoi PureScript ?

Pourquoi PureScript est-il très présent dans mes projets ? 

Car c'est un langage directement **ancré** dans les recherches les plus **avancées** (i.e. Haskell), à très haute densité conceptuelle, particulièrement puissant compte-tenu de la moderne préférence pour la **type safety** (i.e. ce qui protège le code d'une immense classe de bugs potentiels), et très pragmatique par ailleurs, car **ouvert** au **legacy** (FFI). C'est donc un langage capable de s'**hybrider** intelligemment à l'existant, capable de travailler de très près avec des langages complètement différents. Quand on code en PureScript, on code en fait aussi (si on le souhaite) en Go, en C++, en Scheme, en PHP, en Python, en Lua, en JavaScript/TypeScript, en Erlang, etc. Et on ne le fait pas de manière dispersée, on le fait dans la **même base de code**. PureScript est un **hub central** mettant à profit chacun de ces langages/écosystèmes/runtimes, avec leurs points forts. Ce n'est donc pas un langage ordinaire, au sens usuel du terme. C'est aussi un langage proxy, à très forte valeur ajoutée (abstractions, design, théorie sous-jacente, conventions...). 

Sa courbe d'adoption ressemble à celle d'Haskell : [organique](https://youtu.be/re96UgMk6GQ?t=728) (i.e. up-plateau-up-plateau...). C'est à mon sens le meilleur scénario possible, car son évolutivité est encore libre (non bloquée par le risque de casser un existant massif), mais suffisamment influencée par de réels besoins (adoption significative, en remplacement de TypeScript, par exemple).

Concernant l'IA, j'ai également eu l'occasion d'exprimer mes idées sur LinkedIn, en échangeant avec des pairs. Je crois que l'un des messages qui illustre le mieux ma conviction est celui-ci :

<img width="419" height="878" alt="Screenshot 2026-08-29 at 12 31 41" src="https://github.com/user-attachments/assets/fe108470-2bdb-470a-bace-a07171f641c2" />

#### 🏛️ En pratique : typurs

La prochaine fois que vous voyez un projet réécrit en Rust, posez-vous cette question : **« Et si on l'écrivait en PureScript et qu'on laissait le compilateur écrire le Rust ? »**

C'est le pari que je teste avec [**typurs**](https://github.com/0x000000000000000000001/typurs), une réécriture expérimentale du compilateur TypeScript 7 en PureScript : il vérifie vos fichiers TypeScript et génère du JavaScript. L'objectif est de voir si une réécriture en PureScript peut être aussi pratique que du Rust écrit à la main, et dans quels cas elle devient même préférable.

Supposons même qu'une IA puisse réécrire tout le projet dans un nouveau langage en une nuit. **Votre équipe pourrait-elle relire en toute confiance un correctif dans ce langage dès le lendemain matin ?** Maîtriser un nouveau langage et ses outils prend du temps. Nous souhaitons que les personnes qui comprennent le code aujourd'hui puissent encore le corriger demain, même si nous changeons le langage dans lequel il est traduit.

**Quel langage sera le plus rapide dans dix ans ?** Nous pouvons nous permettre d'attendre dix ans pour le savoir.

Aujourd'hui, [purust](https://github.com/0x000000000000000000001/purust) traduit mon code PureScript en Rust, ce qui produit un programme autonome capable de transformer des fichiers `.ts` en `.js`. Pour tester une version Go avec [gopurs](https://github.com/0x000000000000000000001/gopurs), il me faudrait seulement adapter quatre modules techniques (pour des tâches comme la lecture de fichiers ou le travail en parallèle). Imaginons maintenant qu'un nouveau langage, appelons-le **Foo**, s'impose demain : avec un compilateur PureScript vers Foo et quelques fichiers pour ces mêmes briques de base, tout le cœur du programme serait traduit automatiquement, sans réécrire sa logique.

Cette nouvelle version irait-elle plus vite ? Nous vérifierions d'abord qu'elle signale exactement les mêmes erreurs et produit le même JavaScript, puis nous laisserions les benchmarks trancher.

**Mêmes règles. Même comportement. Même base de code.**

[![Course imaginaire. Go menait hier, Rust mène aujourd'hui et Foo pourrait prendre la tête demain. Dans le quatrième couloir, la caméra PureScript reste à hauteur de Rust.](assets/purescript-race.png)](https://github.com/0x000000000000000000001/typurs)

Dans cette course imaginaire, Go menait hier, Rust mène aujourd'hui, et Foo pourrait prendre la tête demain. **PureScript, c'est la caméra** : elle reste à hauteur de celui qui est en tête.

**Et le meilleur dans tout ça ? Nous pouvons encourager tout le monde.** Chaque progrès dans Rust, Go, C, Zig, ou dans un langage qui n'a pas encore été inventé, peut offrir au même code PureScript une manière plus rapide, plus légère ou plus portable de s'exécuter.

---

### 🔬 Mes axes de recherche actuels

* 🧩 **Agnosticisme d'exécution (Runtime agnosticism)** : Comme expliqué plus haut, je conçois donc des logiques métier pures, découplée des environnements d'exécution spécifiques, traditionnellement associés aux langages mainstream de l'industrie. Mon travail actuel consiste à amener la programmation fonctionnelle stricte dans des endroits où on son apport est le plus spectaculaire (e.g. comme [ici](https://github.com/0x000000000000000000001/phpurs) avec PHP, [ici](https://discourse.purescript.org/t/leveraging-a-blazing-fast-runtime-a-new-go-backend-for-purescript/5841) avec Go, etc.), en tirant parti d'écosystèmes massifs existants sans sacrifier la sûreté de typage avancée. J'ai la conviction profonde que l'ère des guerres de religion entre langages de programmation est **révolue**. Il est temps de profiter des forces de chaque langage (ex: Erlang pour la tolérance aux pannes, PHP pour le déploiement omniprésent, Node.js pour les I/O asynchrones, C/C++/Rust/Chez Scheme pour la vitesse d'exécution brute, etc.) en favorisant un dialogue intelligent entre eux. Cela peut notamment se faire via un langage suffisamment abstrait pour agir comme une couche universelle, sans souffrir du syndrome du *"plus petit dénominateur commun"* (ex: Haxe), et en offrant une FFI et une compilation optimisées/puissantes. Je parle plus longuement de ce sujet [dans cet article](https://dev.to/0x1/the-ultimate-polymorphism-purescript-as-a-universal-language-5gdi), et j'en ai fait une [preuve testable publiquement](https://github.com/0x000000000000000000001/b8x.pub#-runtime-agnostic-in-the-real-world), [partagée](https://discourse.purescript.org/t/leveraging-70-of-the-web-a-php-backend-for-purescript/5340) avec un petit nombre d'ingénieurs, avec qui je travaille, et initiés au sujet. Pour rendre cet agnosticisme réellement industriel, mon travail implique du _Compiler Engineering_ : au-delà de l'architecture, je conçois des **compilateurs** pour retrouver des écosystèmes complets (avec performance native) comme Go ou PHP (via TCO, DCE, monomorphisation, portage intégral de _Standard Libraries_...), tout en préservant la possibilité d'utiliser des langages hautement expressifs et fidèles à la pensée pure (dénuée des contingences matérielles de la machine). <br /><br /><img width="600" alt="Screenshot 2026-07-18 at 18 55 37" src="https://github.com/user-attachments/assets/3315e213-67d8-4dee-924f-9ef2fb90a49f" /><br /><br />

* ⚡ **Architectures "Lock-free"** : J'explore des patterns d'Event Sourcing intéressants ([POC](https://github.com/0x000000000000000000001/ccc-postgres-concurrency-proof/tree/feat/cco), que j'ai initialement discuté [ici](https://github.com/ricofritzsche/ccc-postgres-concurrency-proof/issues/1), également implémenté dans un [projet réel](https://github.com/0x000000000000000000001/b8x.pub#%EF%B8%8F-event-sourcing-architecture-postgresql-native)). Je me concentre sur la capacité à pousser des bases de données monolithiques (comme PostgreSQL) à une échelle FAANG (60k+ TPS) en utilisant des paradigmes sur-mesure comme le DDD sans agrégat (*Aggregateless DDD*), les *Context Collision Observers* (CCO) et l'optimistic batching. <br /><br /><img width="600" alt="Screenshot 2026-07-18 at 18 42 49" src="https://github.com/user-attachments/assets/3218a122-d638-439e-9df1-50c978d46cb6" /><br /><br />

* 📐 **FP pure et Théorie des Catégories** : Je passe par la rigueur mathématique, non seulement pour la beauté de la théorie elle-même (merci [Milewski](https://bartoszmilewski.com) ❤️), mais pour résoudre des problèmes d'ingénierie notoirement difficiles : la concurrence, l'état distribué, l'invalidation de cache, les "machines à remonter le temps" (Time Travel Debugging), la symétrie architecturale, etc. <br /><br /><img width="600" alt="Category-theoretic-approach-to-social-choice-theory-IMD" src="https://github.com/user-attachments/assets/58a23bf4-c036-4378-a0ac-278c26e6b7f5" /><br /><br />

---

### 🔄 Les bascules techniques dont je suis coutumier :

<table>
  <thead>
    <tr>
      <th>Thème</th>
      <th>Avant</th>
      <th>Après</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5"><b>Paradigme</b></td>
      <td>Ad-hoc Constructs</td>
      <td>Formal Foundations <i>(e.g. Lambda Calculus, Category Theory: Typeclasses, ADTs, Functors & Monads, Algebraic Effects, Polymorphic Variants, Type|Kind-Level Programming, Phantom Types...)</i></td>
    </tr>
    <tr>
      <td>GoF Design Patterns</td>
      <td>Algebraic Abstractions</td>
    </tr>
    <tr>
      <td>Imperative</td>
      <td>Declarative</td>
    </tr>
    <tr>
      <td>Statements</td>
      <td>Expressions</td>
    </tr>
    <tr>
      <td>Code as Text</td>
      <td>Code as (irrefutable) Mathematical Proof Trees <i>(i.e. isomorphisme de Curry-Howard)</i></td>
    </tr>
    <tr>
      <td rowspan="5"><b>Safety</b></td>
      <td>Implicit Hell</td>
      <td>Explicit Types, Constraints & Effects</td>
    </tr>
    <tr>
      <td>Primitive Obsession</td>
      <td>Zero-Cost Abstractions</td>
    </tr>
    <tr>
      <td>Defensive Programming</td>
      <td>MISU <i>(Make Illegal States Unrepresentable)</i></td>
    </tr>
    <tr>
      <td>Runtime Errors</td>
      <td>Compile-Time Safety <i>(Hindley-Milner, System F...)</i></td>
    </tr>
    <tr>
      <td>Bug Detection</td>
      <td>Bug Prevention</td>
    </tr>
    <tr>
      <td rowspan="5"><b>Architecture</b></td>
      <td>Database-Driven & Framework-Driven</td>
      <td>Domain-Driven & Context-Centric (voir les travaux de <a href="https://urlr.me/2pkmja">Rico Fritzsche</a>)</td>
    </tr>
    <tr>
      <td>Horizontal Layers</td>
      <td>Hexagonal & Vertical Layers</td>
    </tr>
    <tr>
      <td>Leaky Abstractions</td>
      <td>Hermetic Abstractions</td>
    </tr>
    <tr>
      <td>Human Discipline</td>
      <td>Type-Enforced Architecture++ <i>(e.g. TypeScript ➔ PureScript)</i></td>
    </tr>
    <tr>
      <td>Single-Runtime Language Lock-in</td>
      <td>Runtime-Agnostic Language <i>(Browser, Node/V8, Erlang/BEAM, ...)</i> (plus d'explications <a href="https://urlr.me/4cEkGH">ici</a>)</td>
    </tr>
    <tr>
      <td rowspan="6"><b>Data & Performance</b></td>
      <td>CRUD</td>
      <td>High-Performance Event Sourcing & CQRS (exemple <a href="https://urlr.me/qSgyDM">ici</a>)</td>
    </tr>
    <tr>
      <td>Nested Mutations</td>
      <td>Immutables & Optics <i>(Lenses, Prisms...)</i></td>
    </tr>
    <tr>
      <td>UI: 2-Way Data Binding</td>
      <td>TEA <i>(The Elm Architecture)</i></td>
    </tr>
    <tr>
      <td>Single-Threaded</td>
      <td>Concurrent & Parallel-Threaded</td>
    </tr>
    <tr>
      <td>RAM-heavy (€€€)</td>
      <td>Disk-optimized (€)</td>
    </tr>
    <tr>
      <td>API & Ops Time in N ms</td>
      <td>... in N/10 or N/100 ms</td>
    </tr>
  </tbody>
</table>

---

### 🧠 Philosophie : un transfert de complexité sain

Je tiens à rassurer sur un point : j'ai conscience de la complexité de mes descriptions. Tout cela ne vise pas à complexifier pour complexifier, mais au contraire à accueillir, au même niveau, la complexité accrue qui accompagne votre croissance. Il faut voir cela comme un **transfert** de complexité : la logique interne de l'entreprise se compliquant (e.g. trafic des clients, parc de serveurs, équipes internes...), il s'agit d'y répondre par des **tampons conceptuels denses** qui **capturent** cette complexité, évitant ainsi de dénaturer vos interfaces, celles des développeurs, votre organisation interne, etc. J'ai la conviction indurée, profonde, qu'une technique riche soulage l'ensemble d'un groupe. Cela vise donc moins à intimider qu'à vous proposer une vision crédible des choses, **éléments tangibles** à l'appui. À mon sens, la bonne complexité est la complexité intentionnelle, contrôlée, en opposition à une complexité contingente et accidentelle, fuitant jusqu'au produit lui-même, et ressentie par les clients et/ou les développeurs.

<br />
<img width="600" alt="Screenshot 2026-07-18 at 18 59 25" src="https://github.com/user-attachments/assets/a52d34c9-23b7-4604-abac-62f2a3f065d6" />
<br />
<br />

Un certain nombre de ces choix sont déterminants dans le cadre d'une politique d'entreprise orientée IA. D'un point de vue agentique, une IA se voit notamment offrir des rails et des garde-fous (e.g. Hindley-Milner, System F...) qui réduisent considérablement son espace de recherche stochastique.

---

### 💬 Discutons !

Si ce petit manifeste vous intrigue, n'hésitez pas à me contacter pour des échanges plus approfondis ailleurs, entre **humains** !

Sur un plan technique, je serais ravi d'échanger autour de : runtime agnosticism, Event Sourcing, PLT & compilers, FP, Category Theory, les entrailles de Postgres...

Et/ou sur un plan plus général, parlons de vos **projets concrets** !

<img width="800" alt="WhatsApp Image 2026-07-18 at 19 19 43" src="https://github.com/user-attachments/assets/064ccc1b-4a94-4d2e-b520-091f7d70e7c4" />

_(Photo prise/stylisée avec un Kodak, en 2026, et en Écosse : je suis un coureur de longue date, et j'ai l'habitude de faire l'équivalent kilométrique d'entre 1 et 3 marathons par semaine, dans des cadres aussi naturels que possible)_
