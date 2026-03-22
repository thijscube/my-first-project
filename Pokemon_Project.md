# Pokemon Project — Opbouw

## Fase 1 — De basis (HTML + PHP + SQL)

- Maak de tabel pokemon aan in de database
- Toon een simpele lijst van pokémons op een pagina
- Voeg handmatig een paar pokémons toe via phpMyAdmin

## Fase 2 — CRUD

- Pokémons toevoegen via een formulier op de pagina
- Pokémons bewerken
- Pokémons verwijderen

## Fase 3 — Meerdere tabellen

- Een tabel voor pokémon types aanmaken (fire, water, grass, etc.)
- Pokémons koppelen aan een type
- Filteren op type op de overzichtspagina

## Fase 4 — Gebruikers

- Een loginsysteem bouwen (registreren + inloggen)
- Elke gebruiker heeft zijn eigen pokémon collectie
- Alleen ingelogde gebruikers kunnen pokémons toevoegen of verwijderen

## Fase 5 — Zoeken & sorteren

- Zoekbalk toevoegen om op naam te zoeken
- Sorteren op naam, type of nummer

## Fase 6 — De echte Pokémon API

- Verbinding maken met de open PokéAPI (pokeapi.co)
- Data ophalen van een echte pokémon op basis van naam of nummer
- Die data importeren in je eigen database

## Fase 7 — Uitbreidingen (vrije keuze)

- Statistieken per pokémon (HP, aanval, verdediging, etc.)
- Pokémons kunnen ruilen tussen gebruikers

---

# Voorbereiding — Je Database Aanmaken in phpMyAdmin

## Stap 1 — Start XAMPP op

Open het XAMPP Control Panel en zorg dat de volgende twee services **groen** zijn:

- Apache
- MySQL

## Stap 2 — Open phpMyAdmin

Open je browser en ga naar: http://localhost/phpmyadmin

## Stap 3 — Maak een nieuwe database aan

1. Klik links bovenaan op **"Nieuw"**
2. Vul bij **"Databasenaam"** in: `pokemon_db`
3. Kies bij collation voor: `utf8_general_ci`
4. Klik op **"Aanmaken"**

✅ `pokemon_db` verschijnt nu in de lijst aan de linkerkant.

### Checklist

- [ ] XAMPP staat aan (Apache + MySQL groen)
- [ ] phpMyAdmin opent in de browser
- [ ] De database `pokemon_db` is aangemaakt

---

# Voorbereiding — Verbinding Maken met de Database vanuit PHP

## Stap 1 — Maak een nieuw bestand aan

Maak in je projectmap een bestand aan met de naam `db.php`.

## Stap 2 — Schrijf de verbindingscode

Zet de volgende code in `db.php`:

```php
<?php
$host = "localhost";
$dbname = "pokemon_db";
$username = "root";
$password = "";

try {
    $pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=utf8", $username, $password);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    echo "Verbinding gelukt!";
} catch (PDOException $e) {
    echo "Verbinding mislukt: " . $e->getMessage();
}
?>
```

## Stap 3 — Test de verbinding

Open je browser en ga naar: http://localhost/jouwprojectnaam/db.php

Je ziet één van de volgende meldingen:

- **"Verbinding gelukt!"** → ✅ Alles werkt, ga door naar Fase 1.
- **"Verbinding mislukt: ..."** → ❌ Controleer of MySQL groen staat in XAMPP.

## Stap 4 — Verwijder de testmelding

Werkt alles? Verwijder dan de regel `echo "Verbinding gelukt!";` uit de code. Dit bestand is straks alleen bedoeld om de verbinding te maken, niet om iets te tonen.

### Checklist

- [ ] `db.php` is aangemaakt in de projectmap
- [ ] De browser toont "Verbinding gelukt!"
- [ ] De echo regel is weer verwijderd

---

# Fase 1 — Stap 1: De Pokémon Tabel Aanmaken en Tonen

## Wat is een tabel?

Een tabel is een plek in je database waar je gegevens opslaat. Vergelijk het met een Excel-sheet: je hebt kolommen (zoals "name" of "type") en rijen (één rij per pokémon).

Elke tabel heeft altijd een kolom `id`. Dit is een uniek nummer dat automatisch wordt toegewezen aan elke rij, zodat de database altijd precies de juiste rij kan terugvinden.

## Stap 1.1 — Maak de tabel aan

Ga naar http://localhost/phpmyadmin en klik links op `pokemon_db`.

Klik op het tabblad **SQL** en plak de volgende code erin:

```sql
CREATE TABLE pokemon (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pokedex_number INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(50) NOT NULL
);
```

Klik op **"Uitvoeren"**.

✅ De tabel `pokemon` verschijnt nu in de lijst aan de linkerkant.

## Stap 1.2 — Voeg een paar pokémons toe

Klik op de tabel `pokemon` en dan op het tabblad **"Invoegen"**. Voeg de volgende drie pokémons handmatig toe:

| pokedex_number | name | type |
|---|---|---|
| 1 | Bulbasaur | Grass |
| 4 | Charmander | Fire |
| 7 | Squirtle | Water |

Het veld `id` laat je leeg, dat vult de database zelf in.

## Stap 1.3 — Controleer de data

Klik op het tabblad **"Bladeren"**. Je ziet nu de drie pokémons staan met een automatisch id.

## Stap 1.4 — Toon de pokémons op je pagina

Maak een bestand `index.php` aan in je projectmap en zorg dat het volgende werkt:

- Laad de databaseverbinding in vanuit `db.php`
- Haal alle pokémons op uit de database, gesorteerd op `pokedex_number`
- Toon ze op de pagina in een HTML tabel met de kolommen **#**, **Name** en **Type**

### Hint

```php
$statement = $pdo->query("JOUW SQL QUERY HIER");
$pokemon_list = $statement->fetchAll();
```

### Checklist

- [ ] De tabel `pokemon` is aangemaakt
- [ ] Er staan drie pokémons in de tabel
- [ ] `index.php` is aangemaakt
- [ ] De pagina toont de drie pokémons in een tabel gesorteerd op `pokedex_number`

---

# Fase 1 — Stap 2: Pokémons Toevoegen via een Formulier

## Wat moet je doen?

- Maak een nieuw PHP bestand aan in je projectmap. Hierin wordt de code geschreven om een pokémon toe te voegen.
- Maak een HTML formulier met de velden voor `pokedex_number`, `name` en `type`
- Verwerk het formulier in PHP zodat de ingevulde data wordt opgeslagen in de database
- Voeg een link toe op `index.php` naar dit nieuwe bestand
- Voeg na het opslaan een redirect toe terug naar `index.php`

### Hint

```php
$statement = $pdo->prepare("JOUW SQL QUERY HIER");
$statement->execute([
    'pokedex_number' => $_POST['pokedex_number'],
    // vul de rest zelf in
]);
```

### Checklist

- [ ] Er is een nieuw PHP bestand aangemaakt met een werkend formulier
- [ ] Ingevulde pokémons worden opgeslagen in de database
- [ ] Na het opslaan wordt je doorgestuurd naar `index.php`
- [ ] De nieuwe pokémon is zichtbaar in de tabel op `index.php`

---

# Fase 1 — Stap 3: Pokémons Bewerken

## Wat moet je doen?

- Maak een nieuw PHP bestand aan voor het bewerken van een pokémon
- Voeg op `index.php` per pokémon een "Edit" link toe die het `id` meegeeft in de URL
- Haal op basis van dat `id` de juiste pokémon op uit de database
- Vul het formulier voorin met de huidige gegevens van die pokémon
- Sla de aangepaste gegevens op in de database en stuur daarna door naar `index.php`

### Hint

Het `id` uit de URL haal je op via:

```php
$id = $_GET['id'];
```

En om de huidige gegevens op te halen gebruik je `fetch()` in plaats van `fetchAll()`.

### Checklist

- [ ] Er is een nieuw PHP bestand aangemaakt voor het bewerken van een pokémon
- [ ] De "Edit" link op `index.php` geeft het juiste `id` mee
- [ ] Het formulier is vooringevuld met de huidige gegevens
- [ ] De aangepaste gegevens worden opgeslagen in de database
- [ ] Na het opslaan wordt je doorgestuurd naar `index.php`

---

# Fase 1 — Stap 4: Pokémons Verwijderen

## Wat moet je doen?

- Voeg op `index.php` per pokémon een "Delete" link toe die het `id` meegeeft in de URL
- Maak een nieuw PHP bestand aan dat het verwijderen afhandelt
- Verwijder de juiste pokémon uit de database op basis van het `id`
- Stuur daarna door naar `index.php`

### Hint

```php
$statement = $pdo->prepare("JOUW SQL QUERY HIER");
$statement->execute(['id' => $_GET['id']]);
```

### Checklist

- [ ] De "Delete" link op `index.php` geeft het juiste `id` mee
- [ ] De juiste pokémon wordt verwijderd uit de database
- [ ] Na het verwijderen wordt je doorgestuurd naar `index.php`

---

# Fase 3 — Stap 1: Types Tabel Aanmaken

## Wat moet je doen?

- Je hebt al eerder een tabel aangemaakt. Maak op dezelfde manier een nieuwe tabel `pokemon_type` aan met de volgende kolommen: `id` en `type_name`
- Voeg de volgende types handmatig toe via phpMyAdmin: Fire, Water, Grass, Electric, Psychic, Normal

### Checklist

- [ ] De tabel `pokemon_type` is aangemaakt met de types erin

---

# Fase 3 — Stap 2: Pokémons Koppelen aan een Type

## Wat moet je doen?

- De tabel `pokemon` heeft nu een kolom `type` met tekst. Dit gaan we vervangen door een verwijzing naar de `pokemon_type` tabel
- Voeg een kolom `type_id` toe aan de `pokemon` tabel
- Verwijder daarna de kolom `type` uit de `pokemon` tabel. Je wilt niet dat dezelfde informatie op twee plekken staat, want dan kunnen ze uit sync raken. Stel je voor dat je een type hernoemt: dan moet je dat op tientallen plekken aanpassen in plaats van één keer in de `pokemon_type` tabel. Dit principe heet **database normalisatie**. Meer info: https://www.w3schools.com/sql/sql_ref_normalization.asp
- Koppel je bestaande pokémons aan het juiste type. Dit doe je door bij elke pokémon in de tabel `pokemon` het veld `type_id` te vullen met het `id` dat overeenkomt met het juiste type in de tabel `pokemon_type`. Kijk dus eerst welk `id` bijvoorbeeld Fire heeft in `pokemon_type`, en vul dat nummer in bij Charmander.

### Checklist

- [ ] De kolom `type_id` is toegevoegd aan de tabel `pokemon`
- [ ] De kolom `type` is verwijderd uit de tabel `pokemon`
- [ ] De pokémons zijn gekoppeld aan het juiste type

---

# Fase 3 — Stap 3: Type Tonen op de Overzichtspagina

## Wat moet je doen?

- Pas `index.php` aan zodat de naam van het type getoond wordt in plaats van een `id`
- Om data uit twee tabellen tegelijk op te halen heb je een JOIN nodig in je SQL query. Lees hier hoe dat werkt: https://www.w3schools.com/sql/sql_join.asp

### Voorbeeld JOIN:

```sql
SELECT orders.order_date, customers.customer_name
FROM orders
JOIN customers ON orders.customer_id = customers.id
```

### Checklist

- [ ] `index.php` toont de naam van het type in plaats van een `id`

---

# Fase 3 — Stap 4: Filteren op Type

## Wat moet je doen?

- Voeg op `index.php` een lijst met alle types toe waarop de gebruiker kan klikken
- Als een gebruiker op een type klikt wordt de pagina herladen en worden alleen de pokémons van dat type getoond
- Het geselecteerde type wordt meegegeven in de URL

### Denk aan:

- Je hebt eerder al data opgehaald uit de database, doe hetzelfde voor de types
- Het type in de URL haal je op via `$_GET`
- Als er geen type geselecteerd is toon je gewoon alle pokémons

### Hint

```php
if (isset($_GET['type_id'])) {
    // haal alleen pokémons op van dit type
} else {
    // haal alle pokémons op
}
```

### Checklist

- [ ] Alle types worden getoond op `index.php`
- [ ] Klikken op een type filtert de pokémons
- [ ] Als er geen type geselecteerd is worden alle pokémons getoond

---

# Fase 4 — Stap 1: Trainers Tabel en Koppeltabel Aanmaken

## Nieuwe tabellen aanmaken

- Je hebt al eerder tabellen aangemaakt. Maak op dezelfde manier een tabel `trainers` aan met de volgende kolommen: `id` en `username`
- Voeg via phpMyAdmin handmatig een paar trainers toe zoals Ash, Misty en Brock

## Veel-op-veel relatie

Tot nu toe heb je één-op-veel relaties gebruikt, zoals één type bij meerdere pokémons. Nu gaan we een stap verder: een trainer kan meerdere pokémons hebben, maar dezelfde soort pokémon kan ook bij meerdere trainers horen. Dit heet een **veel-op-veel relatie** en dit los je op met een koppeltabel.

Zoek op Google naar **"SQL many to many relationship"** voor meer uitleg en voorbeelden.

## Koppeltabel aanmaken

- Maak een tabel `trainer_pokemon` aan met de volgende kolommen: `id`, `trainer_id` en `pokemon_id`
- Via deze tabel koppel je een trainer aan een pokémon

### Voorbeeld koppeltabel:

```sql
CREATE TABLE student_course (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT NOT NULL,
    course_id INT NOT NULL
);
```

### Checklist

- [ ] De tabel `trainers` is aangemaakt met een paar trainers erin
- [ ] De koppeltabel `trainer_pokemon` is aangemaakt

---

# Fase 4 — Stap 2: Overzichtspagina Aanpassen voor Trainers

## Wat moet je doen?

- Voeg een dropdown toe op `index.php` waarmee je een trainer kunt selecteren
- Haal via een JOIN de pokémons op die bij de geselecteerde trainer horen
- Je hebt nu twee JOINs nodig: één naar `trainer_pokemon` en één naar `pokemon`

### Voorbeeld data ophalen via twee JOINs:

```sql
SELECT courses.course_name
FROM students
JOIN student_course ON students.id = student_course.student_id
JOIN courses ON student_course.course_id = courses.id
WHERE students.id = ...
```

### Checklist

- [ ] `index.php` toont pokémons gefilterd op de geselecteerde trainer

---

# Fase 4 — Stap 3: Pokémon Toevoegen Aanpassen voor Trainers

## Wat moet je doen?

- Pas je bestaande formulier voor het toevoegen van een pokémon aan
- Voeg een dropdown toe waarmee je een trainer kunt selecteren
- Sla de koppeling op in de tabel `trainer_pokemon` in plaats van in de tabel `pokemon`

### Voorbeeld koppeling opslaan in de koppeltabel:

```php
$statement = $pdo->prepare("INSERT INTO student_course (student_id, course_id) VALUES (:student_id, :course_id)");
$statement->execute([
    'student_id' => $_POST['student_id'],
    'course_id' => $_POST['course_id']
]);
```

### Checklist

- [ ] Bij het toevoegen van een pokémon wordt de koppeling opgeslagen in `trainer_pokemon`

---

# Fase 5 — Stap 1: Zoekbalk

## Wat moet je doen?

- Voeg een zoekbalk toe op `index.php` waarmee je op naam kunt zoeken
- De zoekterm wordt meegegeven in de URL via `$_GET`
- Als er een zoekterm is pas je de SQL query aan zodat alleen pokémons getoond worden die overeenkomen met de zoekterm

> ⚠️ Plak nooit rechtstreeks user input in een SQL query. Dit heet **SQL injection** en is een groot beveiligingsrisico. Zoek op Google naar "SQL injection PHP" voor meer uitleg. Gebruik altijd `prepare()` en `execute()` zodat de database de input veilig verwerkt.

Bij een prepared statement gebruik je `?` als placeholder in je query. De volgorde van de waarden in `execute()` moet overeenkomen met de volgorde van de `?` tekens in je query.

### Voorbeeld veilig zoeken met prepared statements:

```php
$statement = $pdo->prepare("SELECT * FROM products WHERE product_name LIKE ?");
$statement->execute(['%' . $_GET['search'] . '%']);
```

De `%` tekens betekenen dat de zoekterm overal in de naam mag voorkomen, dus niet alleen aan het begin of einde.

### Checklist

- [ ] De zoekbalk werkt en filtert pokémons op naam
- [ ] User input wordt nooit rechtstreeks in een SQL query geplakt

---

# Fase 5 — Stap 2: Sorteren

## Wat moet je doen?

- Voeg op `index.php` knoppen of links toe waarmee je kunt sorteren op `name`, `type` en `pokedex_number`
- De gekozen sortering wordt meegegeven in de URL via `$_GET`
- Pas de SQL query aan zodat de resultaten gesorteerd worden op de gekozen kolom

### Voorbeeld sorteren in SQL:

```sql
SELECT * FROM products
ORDER BY product_name ASC
```

### Voorbeeld zoeken & sorteren combineren:

```php
$search_term = isset($_GET['search']) ? '%' . $_GET['search'] . '%' : '%';
$order_by = isset($_GET['order']) ? $_GET['order'] : 'name';

$statement = $pdo->prepare("SELECT * FROM products WHERE product_name LIKE ? ORDER BY $order_by ASC");
$statement->execute([$search_term]);
```

### Checklist

- [ ] Sorteren op `name`, `type` en `pokedex_number` werkt
- [ ] Zoeken en sorteren kunnen tegelijk werken

---

# Fase 6 — Stap 1: Kennismaking met de PokéAPI

## Wat is een API?

Een API is een manier om data op te halen van een externe server. In plaats van de data zelf bij te houden, vraag je het op bij een andere dienst. De PokéAPI is een gratis API met alle informatie over pokémons, zoals namen, types, statistieken en afbeeldingen.

Volledige documentatie: https://pokeapi.co/docs/v2

De API geeft data terug in **JSON** formaat. Dit is een gestructureerd tekstformaat dat PHP kan omzetten naar een array. Zoek op Google naar **"PHP JSON decode"** voor meer uitleg.

Probeer eerst dit adres te openen in je browser om te zien wat de API teruggeeft:
https://pokeapi.co/api/v2/pokemon/pikachu

De JSON die je ziet is waarschijnlijk één grote lap tekst. Zet **Pretty Print** aan in je browser om het overzichtelijk te maken. In Chrome en Firefox kun je hiervoor de extensie **JSON Formatter** installeren via de extensies store.

Je ziet een grote hoeveelheid JSON data. De gegevens die wij nodig hebben zijn `id`, `name` en `types`.

---

# Fase 6 — Stap 2: Data Ophalen uit de API

## Wat moet je doen?

- Maak een nieuw PHP bestand aan waarin je een pokémon ophaalt uit de PokéAPI op basis van een naam of nummer
- Gebruik `file_get_contents()` om de API aan te roepen
- Verwerk de JSON response naar een PHP array met `json_decode()`

### Voorbeeld API aanroepen en JSON verwerken:

```php
$response = file_get_contents("https://pokeapi.co/api/v2/pokemon/pikachu");
$data = json_decode($response, true);

echo $data['name'];
echo $data['id'];
```

### Checklist

- [ ] De API response is zichtbaar in de browser via https://pokeapi.co/api/v2/pokemon/pikachu
- [ ] Een pokémon wordt opgehaald uit de API op basis van naam of nummer

---

# Fase 6 — Stap 3: Data Importeren in de Database

## Types ophalen en opslaan

Een pokémon kan meerdere types hebben. De types zitten als een array in de JSON response. Je moet dus door alle types heen loopen en per type controleren of het al bestaat in jouw `pokemon_type` tabel. Als het type al bestaat doe je niets, anders sla je het op. Gebruik dan het bijbehorende `type_id` om de koppeling op te slaan in je database.

### Voorbeeld types uit de response halen:

```php
$types = $data['types'];
foreach ($types as $type) {
    $type_name = $type['type']['name'];
    // controleer of dit type al bestaat in jouw pokemon_type tabel
    // als het niet bestaat, sla het dan op
    // als het al bestaat, doe dan niets
}
```

## Pokémon opslaan

- Maak een formulier waarbij de gebruiker een naam of nummer kan invullen
- Haal de data op uit de API op basis van die invoer
- Controleer eerst of de pokémon al bestaat in je `pokemon` tabel op basis van `pokedex_number`. Als de pokémon al bestaat doe je niets, anders sla je hem op
- Sla `name` en `id` op in je `pokemon` tabel
- Loop door de types heen en sla per type de koppeling op via de `pokemon_type` koppeltabel die je eerder hebt aangemaakt

### Voorbeeld controleren of een record al bestaat:

```php
$statement = $pdo->prepare("SELECT * FROM products WHERE product_name = ?");
$statement->execute([$product_name]);
$existing = $statement->fetch();

if (!$existing) {
    // sla op
}
```

### Checklist

- [ ] Als de pokémon al bestaat in de database wordt hij niet opnieuw opgeslagen
- [ ] De naam en het pokédex nummer worden opgeslagen in de `pokemon` tabel
- [ ] De types worden per stuk opgezocht in de `pokemon_type` tabel
- [ ] Als een type al bestaat wordt het niet opnieuw opgeslagen

---

# Fase 7 — Stap 1: Detailpagina

## Wat moet je doen?

- Maak een nieuw PHP bestand aan voor de detailpagina van een pokémon
- Voeg op `index.php` per pokémon een link toe naar deze detailpagina. Het `id` van de pokémon wordt meegegeven in de URL
- Haal op basis van dat `id` de juiste pokémon op uit de database en toon alle gegevens op de pagina

### Checklist

- [ ] Er is een detailpagina aangemaakt voor een pokémon
- [ ] De link op `index.php` verwijst correct naar de detailpagina

---

# Fase 7 — Stap 2: Statistieken

## Wat moet je doen?

Bekijk eerst welke statistieken de PokéAPI teruggeeft voor een pokémon:
https://pokeapi.co/api/v2/pokemon/pikachu

Kijk in de JSON response naar het veld `stats`. Bepaal zelf welke statistieken je wilt opslaan in je database.

- Maak een nieuwe tabel `pokemon_stats` aan. De statistieken moeten gekoppeld worden aan een pokémon. Je hebt dit eerder al opgelost met `type_id` en `trainer_id`, denk op dezelfde manier na over hoe je dit hier oplost
- Pas je bestaande API importeer pagina aan zodat de statistieken ook worden opgeslagen bij het importeren van een pokémon
- Controleer ook hier: als er al statistieken bestaan voor deze pokémon, doe dan niets

### Voorbeeld statistieken uit de response halen:

```php
$stats = $data['stats'];
foreach ($stats as $stat) {
    $stat_name = $stat['stat']['name'];
    $stat_value = $stat['base_stat'];
    // sla op in je pokemon_stats tabel
}
```

## Toon de statistieken op de detailpagina

- Haal de statistieken op uit de `pokemon_stats` tabel op basis van `pokemon_id`
- Toon ze op de detailpagina

### Checklist

- [ ] De tabel `pokemon_stats` is aangemaakt en gekoppeld aan de `pokemon` tabel
- [ ] Statistieken worden opgeslagen bij het importeren via de API
- [ ] Als statistieken al bestaan worden ze niet opnieuw opgeslagen
- [ ] De statistieken worden getoond op de detailpagina

---

# Fase 7 — Stap 3: Paginering op de Overzichtspagina

## Waarom paginering?

Op dit moment worden alle pokémons in één keer geladen op `index.php`. Als je database groeit met honderden of duizenden pokémons wordt de pagina steeds trager omdat alle data in één keer wordt opgehaald. Met paginering laad je alleen de pokémons van de huidige pagina, bijvoorbeeld 10 of 20 per keer. Dit is sneller en gebruiksvriendelijker.

## Paginering instellen

- Bepaal hoeveel pokémons je per pagina wilt tonen
- Het huidige paginanummer wordt meegegeven in de URL via `$_GET`
- Bereken op basis van het paginanummer hoeveel pokémons je moet overslaan

### Voorbeeld LIMIT en OFFSET in SQL:

```sql
SELECT * FROM products
LIMIT 10 OFFSET 20
```

`LIMIT` bepaalt hoeveel resultaten je ophaalt. `OFFSET` bepaalt hoeveel resultaten je overslaat. Als je pagina 3 wilt tonen met 10 items per pagina, sla je de eerste 20 over.

### Voorbeeld OFFSET berekenen:

```php
$per_page = 10;
$current_page = isset($_GET['page']) ? $_GET['page'] : 1;
$offset = ($current_page - 1) * $per_page;
```

## Navigatieknoppen

- Voeg onderaan de pagina knoppen toe voor "Vorige" en "Volgende"
- Haal het totaal aantal pokémons op uit de database om te berekenen hoeveel pagina's er zijn
- Toon de "Vorige" knop niet op pagina 1 en de "Volgende" knop niet op de laatste pagina

De paginanummer link werkt hetzelfde als hoe je eerder het `id` en `type_id` hebt meegegeven in de URL:

```php
<a href="index.php?page=<?= $current_page - 1 ?>">Vorige</a>
<a href="index.php?page=<?= $current_page + 1 ?>">Volgende</a>
```

### Voorbeeld totaal aantal pagina's berekenen:

```php
$total = // haal totaal aantal rijen op uit de database
$total_pages = ceil($total / $per_page);
```

### Checklist

- [ ] De overzichtspagina toont een beperkt aantal pokémons per pagina
- [ ] Het paginanummer wordt meegegeven via de URL
- [ ] De "Vorige" en "Volgende" knoppen werken correct
- [ ] De "Vorige" knop is verborgen op pagina 1
- [ ] De "Volgende" knop is verborgen op de laatste pagina
