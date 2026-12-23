# uklean
[Українська](https://github.com/dmytroshytyi/uklean-readme#%D1%83%D0%BA%D1%80%D0%B0%D1%97%D0%BD%D1%81%D1%8C%D0%BA%D0%B0) · [Français](https://github.com/dmytroshytyi/uklean-readme#fran%C3%A7ais) · [English](https://github.com/dmytroshytyi/uklean-readme#english)

## Français

uklean transforme un énoncé ukrainien en un modèle que Lean 4 peut vérifier. Le compilateur C17 s’appuie sur le dictionnaire VESUM pour identifier les mots et leurs formes. Il détermine ensuite les relations entre les personnes, les objets et les quantités.

[**Se connecter à GitHub**](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean) · [**Accepter une invitation**](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean%2Finvitations) · [Ouvrir le dépôt privé](https://github.com/dmytroshytyi/uklean) · [Accès au projet](#accès-au-projet)

### L’arithmétique du soir

[![L’arithmétique du soir. Les fenêtres s’allument par groupes de nombres impairs. Les vers et les formules Lean 4 défilent ensemble.](Soir.fr.svg)](https://dmytroshytyi.github.io/uklean-readme/ArithmetiqueDuSoir.html#fr)

[Lire le poème strophe par strophe et voir les formules Lean 4](https://dmytroshytyi.github.io/uklean-readme/ArithmetiqueDuSoir.html#fr)

Une fenêtre s’allume, puis trois de plus, puis cinq, puis sept. Au dixième groupe, les dix rangées de dix fenêtres sont éclairées. Le dernier vers dit pourtant « Une seule ». Les cent fenêtres restent allumées. Le regard en choisit une.

uklean reconstitue le décompte à partir de neuf vers. Les images du soir et de la lumière sont annotées à la main. Le trait doré associe chaque vers à sa formule.

### Exemples de l’atelier

Au départ, Olena possède 12 pommes. Les deux phrases suivantes ont presque les mêmes mots. Les terminaisons permettent de savoir qui donne et qui reçoit.

| Phrase saisie | Lecture | Pommes d’Olena |
| --- | --- | ---: |
| **Олена** віддала **Оксані** 5 яблук. | Olena donne cinq pommes à Oksana. | 12 − 5 = **7** |
| **Олені** віддала **Оксана** 5 яблук. | Oksana donne cinq pommes à Olena. | 12 + 5 = **17** |

> Скільки можна разів стрибнути за хвилину якщо 1 стрибок займає 15 секунд?

Combien de sauts de 15 secondes peut-on faire en une minute ? **Quatre** occupent les 60 secondes disponibles. Un cinquième demanderait 75 secondes au total. Le modèle vérifie les deux bornes.

Un bloc commençant par `Відношення.` permet aussi de définir ses propres relations. Si A mène à B et B à C, une règle de transitivité explicite permet de déduire que A mène à C. L’atelier peut comparer plusieurs hypothèses et montrer ce qui change lorsqu’on retire un fait.

[Guide de l’atelier interactif pour les comptes autorisés](https://github.com/dmytroshytyi/uklean/blob/main/docs/atelier.md)

### Les 1 319 exercices

[Explorer les 786 fiches de diagnostic](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html) · [Voir les 26 décisions](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#guidage) · [Examiner les 16 écarts](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#restant)

Les fiches reprennent les 786 exercices que la première version ne résolvait pas. Les résultats ci-dessous portent sur les 1 319 énoncés initiaux.

| Conditions de lecture | Réponses numériques conformes au corrigé |
| --- | ---: |
| Lecture autonome | **1 271** |
| Avec 26 décisions explicites | 1 297 |
| Avec 32 hypothèses scolaires au total | 1 303 |

Les 16 derniers accords nécessitent de modifier 14 prémisses et de reprendre deux données du corrigé. Une [édition distincte](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#revision) adapte 48 énoncés et atteint 1 319 accords. Ces adaptations sont exclues du score autonome sur les textes initiaux.

### De la phrase à la preuve

En mode trilingue, l’ukrainien sert de référence. Lean 4 compare séparément les hypothèses et la conclusion des versions française et anglaise à l’original. Si les quatre équivalences sont établies, il vérifie la règle ukrainienne. Une ambiguïté persistante, une divergence ou l’absence de valeurs satisfaisant les hypothèses peut interrompre la compilation.

<details>
<summary>Voir le schéma de l’architecture</summary>

![Du texte ukrainien à la preuve Lean 4](Architecture.fr.svg)

</details>

La preuve porte sur le modèle obtenu. Il reste à vérifier que ce modèle exprime bien le sens de la phrase.

### Accès au projet

1. **Authentification.** [Se connecter à GitHub](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean) avec le compte qui a reçu l’invitation.
2. **Autorisation.** [Accepter l’invitation à uklean](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean%2Finvitations) ou suivre le lien du courriel reçu, puis [vérifier l’accès au dépôt privé](https://github.com/dmytroshytyi/uklean). Si l’accès est déjà accordé, ouvrir directement le dépôt.
3. **Téléchargement.** Dans le dépôt privé, utiliser `Code` pour Git ou ZIP et [Releases](https://github.com/dmytroshytyi/uklean/releases) pour le binaire Linux x86-64.

Sans accès préalable, demandez une invitation au propriétaire du dépôt. Le lien d’invitation est réservé au compte invité. GitHub peut afficher une erreur 404 pour les autres comptes. L’inscription automatique est encore fermée. Ne publiez aucune donnée personnelle dans les tickets. Les exemples ci-dessus sont publics. L’atelier interactif, le code source et les versions Linux nécessitent une autorisation.

---

## Українська

uklean перетворює український текст на модель, властивості якої перевіряє Lean 4. Компілятор мовою C17 використовує ВЕСУМ для розпізнавання слів та їхніх форм і встановлює зв’язки між людьми, предметами й кількостями.

[**Увійти в GitHub**](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean) · [**Прийняти запрошення**](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean%2Finvitations) · [Відкрити приватний репозиторій](https://github.com/dmytroshytyi/uklean) · [Як отримати доступ](#доступ-до-проєкту)

### Арифметика вечора

[![Засвічується одне вікно, потім ще три, п’ять, сім. Поряд із віршем з’являються відповідні формули Lean 4.](Soir.uk.svg)](https://dmytroshytyi.github.io/uklean-readme/ArithmetiqueDuSoir.html#uk)

[Читати вірш строфа за строфою й переглянути формули Lean 4](https://dmytroshytyi.github.io/uklean-readme/ArithmetiqueDuSoir.html#uk)

Засвічується одне вікно, потім ще три, п’ять, сім. Після десятої групи світяться всі сто вікон. Чому ж в останньому рядку «Одне»? Тепер погляд вирізняє одне вікно серед ста.

uklean відтворює лічбу за дев’ятьма рядками вірша. Образи вечора й світла описано вручну. Золота риска показує, якому рядку відповідає формула.

### Приклади роботи майстерні

Спочатку в Олени було 12 яблук. Закінчення імен показують, хто передає яблука, а хто отримує.

| Введене речення | Що відбулося | Яблук в Олени |
| --- | --- | ---: |
| **Олена** віддала **Оксані** 5 яблук. | Олена віддала п’ять яблук. | 12 − 5 = **7** |
| **Олені** віддала **Оксана** 5 яблук. | Олена отримала п’ять яблук. | 12 + 5 = **17** |

> Скільки можна разів стрибнути за хвилину якщо 1 стрибок займає 15 секунд?

**Чотири рази.** Чотири стрибки тривають 60 секунд, а п’ять потребують 75 секунд. Модель перевіряє обидві межі.

У блоці `Відношення.` можна задавати власні правила. Якщо A веде до B, а B веде до C, то за явно вказаним правилом транзитивності A веде до C. Майстерня порівнює припущення та показує, як зміниться відповідь після вилучення окремого факту.

[Посібник інтерактивної майстерні для користувачів із доступом](https://github.com/dmytroshytyi/uklean/blob/main/docs/atelier.md)

### Перевірка 1 319 задач

[Переглянути 786 карток французькою](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html) · [26 рішень користувача](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#guidage) · [16 розбіжностей](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#restant)

Картки охоплюють 786 задач, які не розв’язувала початкова версія. Серед 1 319 оригінальних умов рушій самостійно отримує **1 271** числовий збіг із відповідями. З 26 явними рішеннями він отримує 1 297 збігів, а з 32 шкільними припущеннями загалом — 1 303.

Для решти 16 потрібні зміни 14 передумов і два числа з розв’язків. В [окремій редакції](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#revision) змінено 48 умов. У ній збігаються всі 1 319 відповідей. Цей результат обліковують окремо від початкових текстів.

### Від речення до доведення

У тримовному режимі український текст є основним. Lean 4 окремо порівнює передумови та висновки французького й англійського перекладів з оригіналом. Після чотирьох перевірок еквівалентності він перевіряє українське правило. Якщо неоднозначність зберігається, переклади суперечать оригіналу або немає значень, які задовольняють передумови, компіляція може зупинитися.

<details>
<summary>Переглянути схему архітектури</summary>

![Від українського тексту до доведення в Lean 4](Architecture.uk.svg)

</details>

Доведення стосується побудованої моделі. Окремо слід перевірити, чи точно вона передає зміст речення.

### Доступ до проєкту

1. **Автентифікація.** [Увійдіть у GitHub](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean) під обліковим записом, якому надіслали запрошення.
2. **Авторизація.** [Прийміть запрошення до uklean](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean%2Finvitations) або скористайтеся посиланням у листі, а потім [перевірте доступ до приватного репозиторію](https://github.com/dmytroshytyi/uklean). Якщо дозвіл уже є, одразу відкрийте репозиторій.
3. **Завантаження.** У приватному репозиторії виберіть `Code` для Git або ZIP чи [Releases](https://github.com/dmytroshytyi/uklean/releases) для готової програми Linux x86-64.

Якщо доступу ще немає, попросіть власника репозиторію надіслати запрошення. Посилання на запрошення діє лише для запрошеного облікового запису. Для інших GitHub може показати помилку 404. Самостійну реєстрацію ще не відкрито. Не публікуйте особисті дані в обговореннях. Приклади вище доступні всім. Інтерактивна майстерня, вихідний код і версії Linux потребують дозволу.

---

## English

uklean turns a Ukrainian statement into a model whose properties Lean 4 can check. The C17 compiler uses the VESUM dictionary to identify words and their forms, then determines the relationships between people, objects and quantities.

[**Sign in to GitHub**](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean) · [**Accept an invitation**](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean%2Finvitations) · [Open the private repository](https://github.com/dmytroshytyi/uklean) · [How to get access](#project-access)

### The Arithmetic of Dusk

[![Windows light up in groups of one, three, five and seven. Each stanza appears alongside its Lean 4 expressions.](Soir.en.svg)](https://dmytroshytyi.github.io/uklean-readme/ArithmetiqueDuSoir.html#en)

[Read the poem one stanza at a time and explore the Lean 4 expressions](https://dmytroshytyi.github.io/uklean-readme/ArithmetiqueDuSoir.html#en)

One window lights up, then three more, then five more, then seven. After ten groups, all hundred windows are lit. Why does the last line say “One”? The observer has picked out a single window.

uklean reconstructs the count from nine lines of verse. The images of evening and light are annotated by hand. A gold line marks the verse that matches each expression.

### Workshop examples

Olena starts with 12 apples. The endings of the names tell us who gives the apples and who receives them.

| Input sentence | Interpretation | Olena’s apples |
| --- | --- | ---: |
| **Олена** віддала **Оксані** 5 яблук. | Olena gives Oksana five apples. | 12 − 5 = **7** |
| **Олені** віддала **Оксана** 5 яблук. | Oksana gives Olena five apples. | 12 + 5 = **17** |

> Скільки можна разів стрибнути за хвилину якщо 1 стрибок займає 15 секунд?

How many 15-second jumps fit into a minute? **Four** take exactly 60 seconds. Five would take 75 seconds. The model checks both bounds.

A block starting with `Відношення.` lets you define relations. If A leads to B and B leads to C, an explicit transitivity rule lets the engine infer that A leads to C. The workshop can compare assumptions and show how removing a fact changes the answer.

[Open the interactive workshop guide with an authorised account](https://github.com/dmytroshytyi/uklean/blob/main/docs/atelier.md)

### The 1,319 exercises

[Explore 786 diagnostic records in French](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html) · [Review 26 decisions](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#guidage) · [Inspect 16 discrepancies](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#restant)

The records cover the 786 exercises the first version could not solve. Across the 1,319 original statements, the engine independently matches **1,271** numerical answers. The count reaches 1,297 with 26 explicit decisions and 1,303 with 32 school conventions in total.

Matching the remaining 16 answers requires changing 14 premises and supplying two values from the solutions. A [separate edition](https://dmytroshytyi.github.io/uklean-readme/Diagnostic.html#revision) revises 48 statements and matches all 1,319 answers. This result is reported separately from the original benchmark.

### From sentence to proof

In trilingual mode, the Ukrainian statement is the reference. Lean 4 checks the premises and conclusion of each French and English translation separately against the original. Once all four equivalences hold, it checks the Ukrainian rule. Persistent ambiguity, disagreement or a lack of values satisfying the premises can stop compilation.

<details>
<summary>View the architecture diagram</summary>

![From Ukrainian text to a Lean 4 proof](Architecture.en.svg)

</details>

The proof applies to the model. A separate check is needed to ensure that the model captures what the sentence means.

### Project access

1. **Authentication.** [Sign in to GitHub](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean) with the account that received the invitation.
2. **Authorisation.** [Accept your invitation to uklean](https://github.com/login?return_to=%2Fdmytroshytyi%2Fuklean%2Finvitations) or follow the link in your invitation email, then [check access to the private repository](https://github.com/dmytroshytyi/uklean). If you already have permission, open the repository directly.
3. **Downloads.** In the private repository, use `Code` for Git or ZIP and [Releases](https://github.com/dmytroshytyi/uklean/releases) for the Linux x86-64 binary.

If you do not have access, ask the repository owner for an invitation. The invitation link works only for the invited account. Other accounts may see a GitHub 404 page. Self-registration is not yet available. Keep personal information out of public issues. These examples are public. The interactive workshop, source code and Linux binaries require permission.

---

[Apache 2.0](LICENSE) · [Attributions](NOTICE) · [GSM8K ukrainien · INSAIT](https://huggingface.co/datasets/INSAIT-Institute/gsm8k_ukr)

**Auteur · Автор · Author — [Dmytro Shytyi](https://github.com/dmytroshytyi)**
