---
title: Date
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Utilities\DateTime\Date` étend la classe native `DateTime` de PHP (et implémente `Stringable`) pour offrir une API fluide, expressive et localisée inspirée de Carbon pour créer, parser, comparer et manipuler des dates, des heures, des fuseaux horaires et des jours ouvrés/fériés.

Elle est accompagnée de deux classes complémentaires dans le même espace de noms :
- `BlitzPHP\Utilities\DateTime\FormatDetector` : détection automatique du format d'une chaîne de date.
- `BlitzPHP\Utilities\DateTime\Holiday` : calcul et personnalisation des jours fériés par pays.

> **Note**  
> La classe `BlitzPHP\Utilities\Date` est conservée uniquement pour compatibilité ascendante et est dépréciée depuis la version 1.9 : utilisez toujours `BlitzPHP\Utilities\DateTime\Date`.

```php
use BlitzPHP\Utilities\DateTime\Date;

$now = Date::now('Europe/Paris', 'fr_FR');
echo $now->addDays(3)->toFormattedDateString();
```

<a name="proprietes-magiques-et-methodes-dynamiques"></a>
### Propriétés magiques et alias dynamiques

`Date` prend en charge l'accès dynamique aux propriétés en lecture (`$date->year`, `$date->month`, `$date->day`, `$date->hour`, `$date->minute`, `$date->second`, `$date->quarter`, `$date->dayOfWeek`, `$date->dayOfYear`, `$date->weekOfMonth`, `$date->weekOfYear`, `$date->timestamp`, `$date->age`, `$date->isToday`, `$date->isLeapYear`, `$date->isWeekend`, `$date->isAm`, etc.) et en écriture (`$date->year = 2026`, `$date->dayOfWeek = 1`, etc.).

Elle expose également des alias dynamiques via `__call()` :
- **Comparaisons** : `eq()` / `equals()` (`equalTo`), `ne()` / `notEquals()` (`notEqualTo`), `gt()` / `isAfter()` (`greaterThan`), `gte()` (`greaterOrEqualTo`), `lt()` / `isBefore()` (`lessThan`), `lte()` (`lessOrEqualTo`).
- **Pas unitaires** : `addOneDay()`, `addOneWeek()`, `addOneMonth()`, `addOneQuarter()`, `addOneYear()`, `addOneHour()`, `addOneMinute()`, `addOneSecond()`, ainsi que leurs équivalents `subOne*()`.
- **Attributs** : `getDaysInMonth()`, `getDaySuffix()`, `getGmtDifference()`, `getSecondsSinceEpoch()`.

<a name="index-des-methodes"></a>
## Index des méthodes

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[addBusinessDays](#method-add-business-days)
[addDay](#method-add-day)
[addDays](#method-add-days)
[addHour](#method-add-hour)
[addHours](#method-add-hours)
[addMinute](#method-add-minute)
[addMinutes](#method-add-minutes)
[addMonth](#method-add-month)
[addMonths](#method-add-months)
[addQuarter](#method-add-quarter)
[addQuarters](#method-add-quarters)
[addSecond](#method-add-second)
[addSeconds](#method-add-seconds)
[addWeek](#method-add-week)
[addWeeks](#method-add-weeks)
[addYear](#method-add-year)
[addYears](#method-add-years)
[age](#method-age)
[convertToDate](#method-convert-to-date)
[convertToTimezone](#method-convert-to-timezone)
[copy](#method-copy)
[copyWith](#method-copy-with)
[create](#method-create)
[createFromAnyFormat](#method-create-from-any-format)
[createFromDate](#method-create-from-date)
[createFromDateTime](#method-create-from-date-time)
[createFromFormat](#method-create-from-format)
[createFromInstance](#method-create-from-instance)
[createFromTime](#method-create-from-time)
[createFromTimestamp](#method-create-from-timestamp)
[daysInMonth](#method-days-in-month)
[difference](#method-difference)
[diffDays](#method-diff-days)
[diffForHumans](#method-diff-for-humans)
[diffForHumansLocale](#method-diff-for-humans-locale)
[diffHours](#method-diff-hours)
[diffInBusinessDays](#method-diff-in-business-days)
[diffInDays](#method-diff-in-days)
[diffInHours](#method-diff-in-hours)
[diffInMinutes](#method-diff-in-minutes)
[diffInMonths](#method-diff-in-months)
[diffInQuarters](#method-diff-in-quarters)
[diffInSeconds](#method-diff-in-seconds)
[diffInWeeks](#method-diff-in-weeks)
[diffInYears](#method-diff-in-years)
[diffMinutes](#method-diff-minutes)
[diffMonths](#method-diff-months)
[diffQuarters](#method-diff-quarters)
[diffSeconds](#method-diff-seconds)
[diffWeeks](#method-diff-weeks)
[diffYears](#method-diff-years)
[endOfDay](#method-end-of-day)
[endOfHour](#method-end-of-hour)
[endOfMinute](#method-end-of-minute)
[endOfMonth](#method-end-of-month)
[endOfQuarter](#method-end-of-quarter)
[endOfSecond](#method-end-of-second)
[endOfWeek](#method-end-of-week)
[endOfYear](#method-end-of-year)
[equalTo](#method-equal-to)
[formatLocalized](#method-format-localized)
[getCalendar](#method-get-calendar)
[getDate](#method-get-date)
[getDateTime](#method-get-date-time)
[getDay](#method-get-day)
[getDayOfWeek](#method-get-day-of-week)
[getDayOfWeekAsString](#method-get-day-of-week-as-string)
[getDayOfYear](#method-get-day-of-year)
[getDefaultDate](#method-get-default-date)
[getDefaultTimezone](#method-get-default-timezone)
[getHour](#method-get-hour)
[getLocale](#method-get-locale)
[getLongDate](#method-get-long-date)
[getMinute](#method-get-minute)
[getMonth](#method-get-month)
[getQuarter](#method-get-quarter)
[getSecond](#method-get-second)
[getShortDate](#method-get-short-date)
[getTime](#method-get-time)
[getWeekOfMonth](#method-get-week-of-month)
[getWeekOfYear](#method-get-week-of-year)
[getWeekStartDay](#method-get-week-start-day)
[getYear](#method-get-year)
[greaterOrEqualTo](#method-greater-or-equal-to)
[greaterThan](#method-greater-than)
[hasTestNow](#method-has-test-now)
[isAm](#method-is-am)
[isBirthday](#method-is-birthday)
[isDst](#method-is-dst)
[isFuture](#method-is-future)
[isHoliday](#method-is-holiday)
[isLeapYear](#method-is-leap-year)
[isLocal](#method-is-local)
[isNextHour](#method-is-next-hour)
[isNextMinute](#method-is-next-minute)
[isNextMonth](#method-is-next-month)
[isNextQuarter](#method-is-next-quarter)
[isNextWeek](#method-is-next-week)
[isNextYear](#method-is-next-year)
[isPast](#method-is-past)
[isPm](#method-is-pm)
[isSameDay](#method-is-same-day)
[isToday](#method-is-today)
[isTomorrow](#method-is-tomorrow)
[isUtc](#method-is-utc)
[isWeekday](#method-is-weekday)
[isWeekend](#method-is-weekend)
[isYesterday](#method-is-yesterday)
[isoFormat](#method-iso-format)
[lessOrEqualTo](#method-less-or-equal-to)
[lessThan](#method-less-than)
[listTimezones](#method-list-timezones)
[next](#method-next)
[notEqualTo](#method-not-equal-to)
[now](#method-now)
[offsetHours](#method-offset-hours)
[offsetMinutes](#method-offset-minutes)
[parse](#method-parse)
[parseLocalized](#method-parse-localized)
[period](#method-period)
[previous](#method-previous)
[quarter](#method-quarter)
[sameAs](#method-same-as)
[setDateFromDateString](#method-set-date-from-date-string)
[setDay](#method-set-day)
[setDefaultDateFormat](#method-set-default-date-format)
[setDefaultTimezone](#method-set-default-timezone)
[setHour](#method-set-hour)
[setLocale](#method-set-locale)
[setMinute](#method-set-minute)
[setMonth](#method-set-month)
[setSecond](#method-set-second)
[setTestNow](#method-set-test-now)
[setTimeFromTimeString](#method-set-time-from-time-string)
[setTimestamp](#method-set-timestamp)
[setTimestampFromString](#method-set-timestamp-from-string)
[setTimezone](#method-set-timezone)
[setTranslations](#method-set-translations)
[setWeekStartDay](#method-set-week-start-day)
[setYear](#method-set-year)
[startOfDay](#method-start-of-day)
[startOfHour](#method-start-of-hour)
[startOfMinute](#method-start-of-minute)
[startOfMonth](#method-start-of-month)
[startOfQuarter](#method-start-of-quarter)
[startOfSecond](#method-start-of-second)
[startOfWeek](#method-start-of-week)
[startOfYear](#method-start-of-year)
[subBusinessDays](#method-sub-business-days)
[subDay](#method-sub-day)
[subDays](#method-sub-days)
[subHour](#method-sub-hour)
[subHours](#method-sub-hours)
[subMinute](#method-sub-minute)
[subMinutes](#method-sub-minutes)
[subMonth](#method-sub-month)
[subMonths](#method-sub-months)
[subQuarter](#method-sub-quarter)
[subQuarters](#method-sub-quarters)
[subSecond](#method-sub-second)
[subSeconds](#method-sub-seconds)
[subWeek](#method-sub-week)
[subWeeks](#method-sub-weeks)
[subYear](#method-sub-year)
[subYears](#method-sub-years)
[timezoneAbbr](#method-timezone-abbr)
[timezoneName](#method-timezone-name)
[toAtomString](#method-to-atom-string)
[toDateString](#method-to-date-string)
[toDateTime](#method-to-date-time)
[toDateTimeString](#method-to-date-time-string)
[toFormattedDateString](#method-to-formatted-date-string)
[toIso8601String](#method-to-iso8601-string)
[toLocaleDateString](#method-to-locale-date-string)
[toLocaleString](#method-to-locale-string)
[toLocaleTimeString](#method-to-locale-time-string)
[toLocalizedString](#method-to-localized-string)
[toRangeString](#method-to-range-string)
[toRfc2822String](#method-to-rfc2822-string)
[toRfc3339String](#method-to-rfc3339-string)
[today](#method-today)
[tomorrow](#method-tomorrow)
[toTimeString](#method-to-time-string)
[toUserTimezone](#method-to-user-timezone)
[weekOfYear](#method-week-of-year)
[withTimezone](#method-with-timezone)
[yesterday](#method-yesterday)

</div>

<a name="reference-des-methodes"></a>
## Référence des méthodes

<a name="method-add-business-days"></a>
#### `addBusinessDays(int $days, ?string $countryCode = null): static`

Ajoute (ou soustrait si `$days < 0`) un nombre de jours ouvrés en ignorant les week-ends et les jours fériés du pays `$countryCode` (ou de la locale de l'instance). Retourne une nouvelle instance :

```php
$date = Date::create('2025-08-01', 'Europe/Paris', 'fr_FR');
$delivery = $date->addBusinessDays(5, 'FR');
```

<a name="method-add-day"></a>
#### `addDay(): static`

Ajoute un jour et retourne une nouvelle instance.

<a name="method-add-days"></a>
#### `addDays(int $value): static`

Ajoute `$value` jours et retourne une nouvelle instance :

```php
$nextWeek = Date::today()->addDays(7);
```

<a name="method-add-hour"></a>
#### `addHour(): static`

Ajoute une heure et retourne une nouvelle instance.

<a name="method-add-hours"></a>
#### `addHours(int $value): static`

Ajoute `$value` heures et retourne une nouvelle instance.

<a name="method-add-minute"></a>
#### `addMinute(): static`

Ajoute une minute et retourne une nouvelle instance.

<a name="method-add-minutes"></a>
#### `addMinutes(float|int $value): static`

Ajoute `$value` minutes (accepte les flottants, par exemple `1.5` pour 1 minute 30 secondes) et retourne une nouvelle instance :

```php
$later = Date::now()->addMinutes(1.5);
```

<a name="method-add-month"></a>
#### `addMonth(bool $overflow = false): static`

Ajoute un mois. Par défaut (`$overflow = false`), borne au dernier jour du mois cible (ex. 31 janvier + 1 mois = 28/29 février).

<a name="method-add-months"></a>
#### `addMonths(float|int $value, bool $overflow = true): static`

Ajoute `$value` mois. Si `$overflow = false`, évite les débordements de fin de mois :

```php
$jan31 = Date::create('2025-01-31');
echo $jan31->addMonths(1, false)->toDateString(); // '2025-02-28'
```

<a name="method-add-quarter"></a>
#### `addQuarter(): static`

Ajoute un trimestre (3 mois) et retourne une nouvelle instance.

<a name="method-add-quarters"></a>
#### `addQuarters(int $value): static`

Ajoute `$value` trimestres et retourne une nouvelle instance.

<a name="method-add-second"></a>
#### `addSecond(): static`

Ajoute une seconde et retourne une nouvelle instance.

<a name="method-add-seconds"></a>
#### `addSeconds(float|int $value): static`

Ajoute `$value` secondes et retourne une nouvelle instance.

<a name="method-add-week"></a>
#### `addWeek(): static`

Ajoute une semaine et retourne une nouvelle instance.

<a name="method-add-weeks"></a>
#### `addWeeks(int $value): static`

Ajoute `$value` semaines et retourne une nouvelle instance.

<a name="method-add-year"></a>
#### `addYear(): static`

Ajoute une année et retourne une nouvelle instance.

<a name="method-add-years"></a>
#### `addYears(int $value): static`

Ajoute `$value` années et retourne une nouvelle instance.

<a name="method-age"></a>
#### `age(): int`

Calcule l'âge en années révolues entre l'instance courante et maintenant :

```php
$age = Date::create('1995-05-15')->age();
```

<a name="method-convert-to-date"></a>
#### `Date::convertToDate(DateTimeInterface|string $date, DateTimeZone|string|null $timezone = null): static`

Convertit une chaîne (y compris des mots-clés relatifs ou un format détecté via `FormatDetector`) ou un `DateTimeInterface` en instance `Date` :

```php
$date = Date::convertToDate('2025-03-10 14:00:00', 'Europe/Paris');
```

<a name="method-convert-to-timezone"></a>
#### `convertToTimezone(DateTimeZone|string $timezone): static`

Retourne une nouvelle instance convertie dans le fuseau horaire `$timezone` (alias de [`withTimezone()`](#method-with-timezone)).

<a name="method-copy"></a>
#### `copy(): static`

Retourne un clone indépendant de l'instance courante.

<a name="method-copy-with"></a>
#### `copyWith(array $changes): static`

Retourne une copie de la date en modifiant uniquement les composantes spécifiées (`year`, `month`, `day`, `hour`, `minute`, `second`) :

```php
$newDate = $date->copyWith(['year' => 2026, 'hour' => 9]);
```

<a name="method-create"></a>
#### `Date::create(string $time = 'now', DateTimeZone|string|null $timezone = null, ?string $locale = null): static`

Crée une nouvelle instance `Date` :

```php
$date = Date::create('2025-06-15 10:30:00', 'Europe/Paris', 'fr_FR');
```

<a name="method-create-from-any-format"></a>
#### `Date::createFromAnyFormat(string $datetime, DateTimeZone|string|null $timezone = null): static`

Crée une instance `Date` en détectant automatiquement le format grâce à [`FormatDetector::detect()`](#formatdetector). Lève une `InvalidArgumentException` si le format est inconnu :

```php
$d1 = Date::createFromAnyFormat('31/12/2025');
$d2 = Date::createFromAnyFormat('2025-12-31T14:30:00+01:00');
$d3 = Date::createFromAnyFormat('1735689600');
```

<a name="method-create-from-date"></a>
#### `Date::createFromDate(?int $year = null, ?int $month = null, ?int $day = null, DateTimeZone|string|null $timezone = null, ?string $locale = null): static`

Crée une instance à partir de l'année, du mois et du jour (heure initialisée à `00:00:00`) :

```php
$date = Date::createFromDate(2025, 12, 25, 'Europe/Paris');
```

<a name="method-create-from-date-time"></a>
#### `Date::createFromDateTime(?int $year = null, ?int $month = null, ?int $day = null, ?int $hour = null, ?int $minutes = null, ?int $seconds = null, DateTimeZone|string|null $timezone = null, ?string $locale = null): static`

Crée une instance à partir de la date et de l'heure complètes :

```php
$date = Date::createFromDateTime(2025, 12, 25, 18, 30, 0, 'Europe/Paris');
```

<a name="method-create-from-format"></a>
#### `Date::createFromFormat(string $format, string $datetime, DateTimeZone|string|null $timezone = null): static`

Crée une instance `Date` à partir d'un format PHP explicite :

```php
$date = Date::createFromFormat('d/m/Y H:i', '25/12/2025 14:30', 'Europe/Paris');
```

<a name="method-create-from-instance"></a>
#### `Date::createFromInstance(DateTimeInterface $dateTime): static`

Crée une instance `Date` à partir de n'importe quel objet `DateTimeInterface` (`DateTime`, `DateTimeImmutable`, etc.).

<a name="method-create-from-time"></a>
#### `Date::createFromTime(?int $hour = null, ?int $minutes = null, ?int $seconds = null, DateTimeZone|string|null $timezone = null): static`

Crée une instance pour la date du jour à l'heure spécifiée :

```php
$meeting = Date::createFromTime(14, 30, 0, 'Europe/Paris');
```

<a name="method-create-from-timestamp"></a>
#### `Date::createFromTimestamp(int $timestamp, DateTimeZone|string|null $timezone = null): static`

Crée une instance à partir d'un timestamp UNIX :

```php
$date = Date::createFromTimestamp(1735689600, 'UTC');
```

<a name="method-days-in-month"></a>
#### `daysInMonth(): int`

Retourne le nombre de jours dans le mois de l'instance (`28` à `31`).

<a name="method-difference"></a>
#### `Date::difference(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): DateInterval`

Calcule et retourne un objet `DateInterval` entre `$date1` et `$date2` (`now` par défaut).

<a name="method-diff-days"></a>
#### `Date::diffDays(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en jours entre deux dates.

<a name="method-diff-for-humans"></a>
#### `diffForHumans(DateTimeInterface|string|null $other = null, bool $absolute = false, ?string $locale = null): string`

Retourne une différence lisible par un humain (par exemple `'il y a 2 jours'`, `'dans 3 mois'`). Supporte `'fr'` et `'en'` par défaut, ou toute locale enregistrée via [`Date::setTranslations()`](#method-set-translations) :

```php
$past = Date::now()->subDays(2);
echo $past->diffForHumans();             // 'il y a 2 jours'
echo $past->diffForHumans(null, true);   // '2 jours'
```

<a name="method-diff-for-humans-locale"></a>
#### `diffForHumansLocale(DateTimeInterface|string|null $other = null, bool $absolute = false): string`

Raccourci pour `diffForHumans($other, $absolute, $this->locale)`.

<a name="method-diff-hours"></a>
#### `Date::diffHours(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en heures entre deux dates.

<a name="method-diff-in-business-days"></a>
#### `diffInBusinessDays(Date $endDate, ?string $countryCode = null, bool $inclusive = true): int`

Calcule le nombre de jours ouvrés (hors week-ends et jours fériés du pays `$countryCode`) entre `$this` et `$endDate` :

```php
$start = Date::create('2025-05-01');
$end   = Date::create('2025-05-10');

$days = $start->diffInBusinessDays($end, 'FR');
```

<a name="method-diff-in-days"></a>
#### `diffInDays(DateTimeInterface|string|null $date = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en jours entre l'instance courante et `$date`.

<a name="method-diff-in-hours"></a>
#### `diffInHours(DateTimeInterface|string|null $date = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en heures entre l'instance courante et `$date`.

<a name="method-diff-in-minutes"></a>
#### `diffInMinutes(DateTimeInterface|string|null $date = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en minutes entre l'instance courante et `$date`.

<a name="method-diff-in-months"></a>
#### `diffInMonths(DateTimeInterface|string|null $date = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en mois entre l'instance courante et `$date`.

<a name="method-diff-in-quarters"></a>
#### `diffInQuarters(DateTimeInterface|string|null $date = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en trimestres entre l'instance courante et `$date`.

<a name="method-diff-in-seconds"></a>
#### `diffInSeconds(DateTimeInterface|string|null $date = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en secondes entre l'instance courante et `$date`.

<a name="method-diff-in-weeks"></a>
#### `diffInWeeks(DateTimeInterface|string|null $date = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en semaines entre l'instance courante et `$date`.

<a name="method-diff-in-years"></a>
#### `diffInYears(DateTimeInterface|string|null $date = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en années entre l'instance courante et `$date`.

<a name="method-diff-minutes"></a>
#### `Date::diffMinutes(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en minutes entre deux dates.

<a name="method-diff-months"></a>
#### `Date::diffMonths(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en mois entre deux dates.

<a name="method-diff-quarters"></a>
#### `Date::diffQuarters(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en trimestres entre deux dates.

<a name="method-diff-seconds"></a>
#### `Date::diffSeconds(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en secondes entre deux dates.

<a name="method-diff-weeks"></a>
#### `Date::diffWeeks(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en semaines entre deux dates.

<a name="method-diff-years"></a>
#### `Date::diffYears(DateTimeInterface|string $date1, DateTimeInterface|string|null $date2 = null, DateTimeZone|string|null $timezone = null): int`

Retourne la différence signée en années entre deux dates.

<a name="method-end-of-day"></a>
#### `endOfDay(): static`

Positionne une nouvelle instance à `23:59:59` du même jour.

<a name="method-end-of-hour"></a>
#### `endOfHour(): static`

Positionne une nouvelle instance à la minute `59`, seconde `59` de l'heure courante.

<a name="method-end-of-minute"></a>
#### `endOfMinute(): static`

Positionne une nouvelle instance à la seconde `59` de la minute courante.

<a name="method-end-of-month"></a>
#### `endOfMonth(): static`

Positionne une nouvelle instance au dernier jour du mois à `23:59:59`.

<a name="method-end-of-quarter"></a>
#### `endOfQuarter(): static`

Positionne une nouvelle instance au dernier jour du trimestre courant à `23:59:59`.

<a name="method-end-of-second"></a>
#### `endOfSecond(): static`

Positionne une nouvelle instance à `999999` microsecondes de la seconde courante.

<a name="method-end-of-week"></a>
#### `endOfWeek(): static`

Positionne une nouvelle instance à la fin de la semaine (`23:59:59`).

<a name="method-end-of-year"></a>
#### `endOfYear(): static`

Positionne une nouvelle instance au 31 décembre à `23:59:59`.

<a name="method-equal-to"></a>
#### `equalTo(DateTimeInterface|string $date, ?string $timezone = null): bool`

Vérifie si la date courante est égale (au format `Y-m-d H:i:s`) à `$date` (dans le fuseau optionnel `$timezone`).

<a name="method-format-localized"></a>
#### `formatLocalized(string $format, ?string $locale = null): string`

Formate la date selon un motif ICU (`IntlDateFormatter`) :

```php
echo Date::now()->formatLocalized('EEEE d MMMM y', 'fr_FR');
```

<a name="method-get-calendar"></a>
#### `getCalendar(): IntlCalendar`

Retourne l'objet `IntlCalendar` correspondant à l'instance et à sa locale.

<a name="method-get-date"></a>
#### `getDate(): string`

Retourne la date au format `Y-m-d`.

<a name="method-get-date-time"></a>
#### `getDateTime(): string`

Retourne la date et l'heure au format `Y-m-d H:i:s`.

<a name="method-get-day"></a>
#### `getDay(): string`

Retourne le jour du mois sur deux chiffres (`01` à `31`).

<a name="method-get-day-of-week"></a>
#### `getDayOfWeek(): int`

Retourne le numéro du jour dans la semaine (`0` à `6`) en tenant compte de `$weekStartDay`.

<a name="method-get-day-of-week-as-string"></a>
#### `getDayOfWeekAsString(): string`

Retourne le nom complet du jour de la semaine (`format('l')`).

<a name="method-get-day-of-year"></a>
#### `getDayOfYear(): int`

Retourne le numéro du jour dans l'année (`0` à `365`).

<a name="method-get-default-date"></a>
#### `getDefaultDate(): string`

Retourne la date formatée selon le format par défaut (`Y-m-d H:i:s` ou celui défini via [`setDefaultDateFormat()`](#method-set-default-date-format)).

<a name="method-get-default-timezone"></a>
#### `Date::getDefaultTimezone(): string`

Retourne le fuseau horaire par défaut configuré sur `Date` (par défaut `'UTC'`).

<a name="method-get-hour"></a>
#### `getHour(): int`

Retourne l'heure (`0` à `23`).

<a name="method-get-locale"></a>
#### `getLocale(): ?string`

Retourne la locale associée à l'instance, ou `null`.

<a name="method-get-long-date"></a>
#### `getLongDate(): string`

Retourne une date longue lisible adaptée à la locale (`'d F Y \à H:i'` en français).

<a name="method-get-minute"></a>
#### `getMinute(): int`

Retourne les minutes (`0` à `59`).

<a name="method-get-month"></a>
#### `getMonth(): int`

Retourne le mois (`1` à `12`).

<a name="method-get-quarter"></a>
#### `getQuarter(): int`

Retourne le trimestre (`1` à `4`).

<a name="method-get-second"></a>
#### `getSecond(): int`

Retourne les secondes (`0` à `59`).

<a name="method-get-short-date"></a>
#### `getShortDate(): string`

Retourne une date courte adaptée à la locale (`'d M Y'` en français).

<a name="method-get-time"></a>
#### `getTime(): string`

Retourne l'heure au format `H:i:s`.

<a name="method-get-week-of-month"></a>
#### `getWeekOfMonth(): int`

Retourne le numéro de la semaine dans le mois (`1` à `5`).

<a name="method-get-week-of-year"></a>
#### `getWeekOfYear(): int`

Retourne le numéro de semaine ISO-8601 dans l'année (`1` à `53`).

<a name="method-get-week-start-day"></a>
#### `getWeekStartDay(): int`

Retourne le jour de début de semaine (`0` = dimanche, `1` = lundi).

<a name="method-get-year"></a>
#### `getYear(): int`

Retourne l'année sur 4 chiffres.

<a name="method-greater-or-equal-to"></a>
#### `greaterOrEqualTo(DateTimeInterface|string $date, ?string $timezone = null): bool`

Vérifie si l'instance est postérieure ou égale à `$date`.

<a name="method-greater-than"></a>
#### `greaterThan(DateTimeInterface|string $date, ?string $timezone = null): bool`

Vérifie si l'instance est strictement postérieure à `$date`.

<a name="method-has-test-now"></a>
#### `Date::hasTestNow(): bool`

Indique si une date de test figée a été définie via [`Date::setTestNow()`](#method-set-test-now).

<a name="method-is-am"></a>
#### `isAm(): bool`

Vérifie si l'heure est antérieure à midi (`hour < 12`).

<a name="method-is-birthday"></a>
#### `isBirthday(DateTimeInterface|string $date): bool`

Vérifie si le jour et le mois (`m-d`) coïncident avec `$date`.

<a name="method-is-dst"></a>
#### `isDst(): bool`

Vérifie si l'heure d'été (*Daylight Saving Time*) est active à cette date.

<a name="method-is-future"></a>
#### `isFuture(): bool`

Vérifie si la date est postérieure à l'instant présent.

<a name="method-is-holiday"></a>
#### `isHoliday(?string $countryCode = null): bool`

Vérifie si la date est un jour férié pour le code pays `$countryCode` via [`Holiday::isHoliday()`](#holiday).

<a name="method-is-leap-year"></a>
#### `isLeapYear(): bool`

Vérifie si l'année de la date est bissextile.

<a name="method-is-local"></a>
#### `isLocal(): bool`

Vérifie si le fuseau horaire de l'instance correspond à `date_default_timezone_get()`.

<a name="method-is-next-hour"></a>
#### `isNextHour(int $value = 1): bool`

Vérifie si la date se situe dans la `$value`-ième heure suivante par rapport à maintenant.

<a name="method-is-next-minute"></a>
#### `isNextMinute(int $value = 1): bool`

Vérifie si la date se situe dans la `$value`-ième minute suivante.

<a name="method-is-next-month"></a>
#### `isNextMonth(int $value = 1): bool`

Vérifie si la date se situe dans le `$value`-ième mois suivant.

<a name="method-is-next-quarter"></a>
#### `isNextQuarter(int $value = 1): bool`

Vérifie si la date se situe dans le `$value`-ième trimestre suivant.

<a name="method-is-next-week"></a>
#### `isNextWeek(int $value = 1): bool`

Vérifie si la date se situe dans la `$value`-ième semaine suivante.

<a name="method-is-next-year"></a>
#### `isNextYear(int $value = 1): bool`

Vérifie si la date se situe dans la `$value`-ième année suivante.

<a name="method-is-past"></a>
#### `isPast(): bool`

Vérifie si la date est antérieure à l'instant présent.

<a name="method-is-pm"></a>
#### `isPm(): bool`

Vérifie si l'heure est égale ou postérieure à midi (`hour >= 12`).

<a name="method-is-same-day"></a>
#### `isSameDay(DateTimeInterface|string $date): bool`

Vérifie si deux dates tombent le même jour calendaire (`Y-m-d`), sans tenir compte de l'heure.

<a name="method-is-today"></a>
#### `isToday(): bool`

Vérifie si la date correspond à aujourd'hui.

<a name="method-is-tomorrow"></a>
#### `isTomorrow(): bool`

Vérifie si la date correspond à demain.

<a name="method-is-utc"></a>
#### `isUtc(): bool`

Vérifie si l'instance est en fuseau UTC (ou avec un décalage nul).

<a name="method-is-weekday"></a>
#### `isWeekday(): bool`

Vérifie si le jour tombe entre lundi et vendredi.

<a name="method-is-weekend"></a>
#### `isWeekend(): bool`

Vérifie si le jour tombe samedi ou dimanche.

<a name="method-is-yesterday"></a>
#### `isYesterday(): bool`

Vérifie si la date correspond à hier.

<a name="method-iso-format"></a>
#### `isoFormat(string $pattern): string`

Formate la date à l'aide de jetons de style ISO/Carbon (`YYYY`, `YY`, `MMMM`, `MMM`, `MM`, `M`, `DD`, `D`, `dddd`, `ddd`, `HH`, `H`, `mm`, `ss`) :

```php
echo Date::now()->isoFormat('dddd DD MMMM YYYY HH:mm');
```

<a name="method-less-or-equal-to"></a>
#### `lessOrEqualTo(DateTimeInterface|string $date, ?string $timezone = null): bool`

Vérifie si l'instance est antérieure ou égale à `$date`.

<a name="method-less-than"></a>
#### `lessThan(DateTimeInterface|string $date, ?string $timezone = null): bool`

Vérifie si l'instance est strictement antérieure à `$date`.

<a name="method-list-timezones"></a>
#### `Date::listTimezones(?string $region = null): array`

Retourne la liste des identifiants de fuseaux horaires PHP (filtrés par code pays si `$region` est fourni).

<a name="method-next"></a>
#### `next(int $dayOfWeek): static`

Retourne la prochaine occurrence du jour de semaine demandé (`0` = dimanche ... `6` = samedi).

<a name="method-not-equal-to"></a>
#### `notEqualTo(DateTimeInterface|string $date, ?string $timezone = null): bool`

Inverse de [`equalTo()`](#method-equal-to).

<a name="method-now"></a>
#### `Date::now(DateTimeZone|string|null $timezone = null, ?string $format = null): static|string`

Retourne l'instant présent (ou la date figée si `setTestNow()` est actif), ou une chaîne formatée si `$format` est fourni.

<a name="method-offset-hours"></a>
#### `offsetHours(): int`

Retourne le décalage horaire par rapport à UTC en heures.

<a name="method-offset-minutes"></a>
#### `offsetMinutes(): int`

Retourne le décalage horaire par rapport à UTC en minutes.

<a name="method-parse"></a>
#### `Date::parse(string $datetime, DateTimeZone|string|null $timezone = null, ?string $locale = null): static`

Parse une chaîne de date/heure (absolue ou relative comme `'first day of April 2025'`) en instance `Date`.

<a name="method-parse-localized"></a>
#### `Date::parseLocalized(string $date, string $format, ?string $locale = null, DateTimeZone|string|null $timezone = null): static`

Parse une date localisée écrite selon un motif ICU (`IntlDateFormatter`) :

```php
$date = Date::parseLocalized('15 mai 2025', 'd MMMM y', 'fr_FR');
```

<a name="method-period"></a>
#### `Date::period(DateTimeInterface|string $start, DateTimeInterface|string $end, string $interval = '1 day'): Generator`

Crée un générateur itérant de `$start` à `$end` avec un pas `$interval` :

```php
foreach (Date::period('2025-01-01', '2025-01-05', '1 day') as $day) {
    echo $day->toDateString() . "\n";
}
```

<a name="method-previous"></a>
#### `previous(int $dayOfWeek): static`

Retourne l'occurrence précédente du jour de semaine demandé (`0` = dimanche ... `6` = samedi).

<a name="method-quarter"></a>
#### `quarter(): int`

Retourne le trimestre courant (`1` à `4`).

<a name="method-same-as"></a>
#### `sameAs(DateTimeInterface|string $testTime, ?string $timezone = null): bool`

Vérifie si les timestamps UNIX des deux dates sont strictement identiques.

<a name="method-set-date-from-date-string"></a>
#### `setDateFromDateString(string $date): static`

Modifie la date (année, mois, jour) à partir d'une chaîne `'YYYY-MM-DD'`.

<a name="method-set-day"></a>
#### `setDay(int|string $value): static`

Retourne une nouvelle instance avec le jour du mois modifié (lève `DateException` si hors bornes pour le mois courant).

<a name="method-set-default-date-format"></a>
#### `Date::setDefaultDateFormat(string $format): void`

Modifie le format par défaut utilisé lors de la conversion en chaîne (`__toString()` et `getDefaultDate()`).

<a name="method-set-default-timezone"></a>
#### `Date::setDefaultTimezone(string $timezone, bool $globaly = false): void`

Définit le fuseau horaire par défaut de `Date` (et de PHP via `date_default_timezone_set()` si `$globaly = true`).

<a name="method-set-hour"></a>
#### `setHour(int|string $value): static`

Retourne une nouvelle instance avec l'heure modifiée (`0` à `23`).

<a name="method-set-locale"></a>
#### `setLocale(string $locale): static`

Définit la locale de l'instance (validée via `ResourceBundle::getLocales()`).

<a name="method-set-minute"></a>
#### `setMinute(int|string $value): static`

Retourne une nouvelle instance avec les minutes modifiées (`0` à `59`).

<a name="method-set-month"></a>
#### `setMonth(int|string $value): static`

Retourne une nouvelle instance avec le mois modifié (`1` à `12` ou nom de mois anglais).

<a name="method-set-second"></a>
#### `setSecond(int|string $value): static`

Retourne une nouvelle instance avec les secondes modifiées (`0` à `59`).

<a name="method-set-test-now"></a>
#### `Date::setTestNow(DateTimeInterface|string|null $datetime = null, DateTimeZone|string|null $timezone = null, ?string $locale = null): void`

Fige l'horloge retournée par `Date::now()`, `Date::today()`, `Date::tomorrow()`, `Date::yesterday()` et `new Date()` pendant les tests unitaires. Appelez `Date::setTestNow()` sans argument pour réinitialiser :

```php
Date::setTestNow('2025-05-01 12:00:00');
// ... assertions ...
Date::setTestNow(); // Réinitialisation
```

<a name="method-set-time-from-time-string"></a>
#### `setTimeFromTimeString(string $time): static`

Modifie l'heure à partir d'une chaîne `'HH:MM:SS'`.

<a name="method-set-timestamp"></a>
#### `setTimestamp(int $timestamp): static`

Définit le timestamp UNIX de l'instance et retourne `$this`.

<a name="method-set-timestamp-from-string"></a>
#### `setTimestampFromString(string $string): static`

Définit le timestamp à partir d'une chaîne interprétée par `strtotime()`.

<a name="method-set-timezone"></a>
#### `setTimezone(DateTimeZone|string $timezone): static`

Change le fuseau horaire de l'instance courante et retourne `$this`.

<a name="method-set-translations"></a>
#### `Date::setTranslations(string $locale, array $translations): void`

Enregistre les traductions personnalisées utilisées par [`diffForHumans()`](#method-diff-for-humans) pour une locale donnée :

```php
Date::setTranslations('es', [
    'year'          => ['año', 'años'],
    'month'         => ['mes', 'meses'],
    'day'           => ['día', 'días'],
    'hour'          => ['hora', 'horas'],
    'minute'        => ['minuto', 'minutos'],
    'second'        => ['segundo', 'segundos'],
    'prefix_future' => 'en ',
    'prefix_past'   => 'hace ',
]);
```

<a name="method-set-week-start-day"></a>
#### `setWeekStartDay(int|string $weekStartDay): static`

Définit le premier jour de la semaine (`0` / `'sunday'` ou `1` / `'monday'`).

<a name="method-set-year"></a>
#### `setYear(int|string $value): static`

Retourne une nouvelle instance avec l'année modifiée.

<a name="method-start-of-day"></a>
#### `startOfDay(): static`

Retourne une nouvelle instance positionnée à `00:00:00`.

<a name="method-start-of-hour"></a>
#### `startOfHour(): static`

Retourne une nouvelle instance positionnée à `HH:00:00`.

<a name="method-start-of-minute"></a>
#### `startOfMinute(): static`

Retourne une nouvelle instance positionnée à `HH:MM:00`.

<a name="method-start-of-month"></a>
#### `startOfMonth(): static`

Retourne une nouvelle instance positionnée au 1er jour du mois à `00:00:00`.

<a name="method-start-of-quarter"></a>
#### `startOfQuarter(): static`

Retourne une nouvelle instance positionnée au 1er jour du trimestre courant à `00:00:00`.

<a name="method-start-of-second"></a>
#### `startOfSecond(): static`

Retourne une nouvelle instance positionnée à `0` microseconde.

<a name="method-start-of-week"></a>
#### `startOfWeek(): static`

Retourne une nouvelle instance positionnée au début de la semaine à `00:00:00`.

<a name="method-start-of-year"></a>
#### `startOfYear(): static`

Retourne une nouvelle instance positionnée au 1er janvier à `00:00:00`.

<a name="method-sub-business-days"></a>
#### `subBusinessDays(int $days, ?string $countryCode = null): static`

Soustrait `$days` jours ouvrés (hors week-ends et jours fériés) et retourne une nouvelle instance.

<a name="method-sub-day"></a>
#### `subDay(): static`

Soustrait un jour et retourne une nouvelle instance.

<a name="method-sub-days"></a>
#### `subDays(float|int $value): static`

Soustrait `$value` jours et retourne une nouvelle instance.

<a name="method-sub-hour"></a>
#### `subHour(): static`

Soustrait une heure et retourne une nouvelle instance.

<a name="method-sub-hours"></a>
#### `subHours(int $value): static`

Soustrait `$value` heures et retourne une nouvelle instance.

<a name="method-sub-minute"></a>
#### `subMinute(): static`

Soustrait une minute et retourne une nouvelle instance.

<a name="method-sub-minutes"></a>
#### `subMinutes(int $value): static`

Soustrait `$value` minutes et retourne une nouvelle instance.

<a name="method-sub-month"></a>
#### `subMonth(): static`

Soustrait un mois et retourne une nouvelle instance.

<a name="method-sub-months"></a>
#### `subMonths(int $value): static`

Soustrait `$value` mois et retourne une nouvelle instance.

<a name="method-sub-quarter"></a>
#### `subQuarter(): static`

Soustrait un trimestre et retourne une nouvelle instance.

<a name="method-sub-quarters"></a>
#### `subQuarters(int $value): static`

Soustrait `$value` trimestres et retourne une nouvelle instance.

<a name="method-sub-second"></a>
#### `subSecond(): static`

Soustrait une seconde et retourne une nouvelle instance.

<a name="method-sub-seconds"></a>
#### `subSeconds(int $value): static`

Soustrait `$value` secondes et retourne une nouvelle instance.

<a name="method-sub-week"></a>
#### `subWeek(): static`

Soustrait une semaine et retourne une nouvelle instance.

<a name="method-sub-weeks"></a>
#### `subWeeks(int $value): static`

Soustrait `$value` semaines et retourne une nouvelle instance.

<a name="method-sub-year"></a>
#### `subYear(): static`

Soustrait une année et retourne une nouvelle instance.

<a name="method-sub-years"></a>
#### `subYears(int $value): static`

Soustrait `$value` années et retourne une nouvelle instance.

<a name="method-timezone-abbr"></a>
#### `timezoneAbbr(): string`

Retourne l'abréviation du fuseau horaire (ex. `'CET'`, `'UTC'`).

<a name="method-timezone-name"></a>
#### `timezoneName(): string`

Retourne le nom complet du fuseau horaire (ex. `'Europe/Paris'`).

<a name="method-to-atom-string"></a>
#### `toAtomString(): string`

Formate la date selon `DATE_ATOM`.

<a name="method-to-date-string"></a>
#### `toDateString(): string`

Retourne la date au format localisé `'yyyy-MM-dd'`.

<a name="method-to-date-time"></a>
#### `toDateTime(): DateTime`

Retourne une instance PHP native `DateTime` équivalente.

<a name="method-to-date-time-string"></a>
#### `toDateTimeString(): string`

Retourne la date et l'heure au format localisé `'yyyy-MM-dd HH:mm:ss'`.

<a name="method-to-formatted-date-string"></a>
#### `toFormattedDateString(): string`

Retourne la date au format lisible localisé (motif ICU `'MMM d, yyyy'`).

<a name="method-to-iso8601-string"></a>
#### `toIso8601String(): string`

Formate la date au format ISO 8601 (`format('c')`).

<a name="method-to-locale-date-string"></a>
#### `toLocaleDateString(?string $locale = null): string`

Retourne la date courte localisée (`IntlDateFormatter::SHORT`, ex. `'31/01/2025'`).

<a name="method-to-locale-string"></a>
#### `toLocaleString(?string $locale = null): string`

Retourne la date et l'heure courtes localisées (ex. `'31/01/2025 13:45'`).

<a name="method-to-locale-time-string"></a>
#### `toLocaleTimeString(?string $locale = null): string`

Retourne l'heure courte localisée (ex. `'13:45'`).

<a name="method-to-localized-string"></a>
#### `toLocalizedString(?string $format = null): string`

Formate la date/heure via `IntlDateFormatter::formatObject()` avec un motif ICU optionnel.

<a name="method-to-range-string"></a>
#### `toRangeString(Date $endDate, ?string $locale = null): string`

Formate intelligemment une plage de dates selon les composantes communes (`'5 janvier 2025'`, `'5 - 10 janvier 2025'`, `'28 janvier - 5 février 2025'` ou `'30 décembre 2024 - 5 janvier 2025'`) :

```php
$start = Date::create('2025-01-05');
$end   = Date::create('2025-01-10');

echo $start->toRangeString($end, 'fr_FR'); // '5 - 10 janvier 2025'
```

<a name="method-to-rfc2822-string"></a>
#### `toRfc2822String(): string`

Formate la date selon `DATE_RFC2822`.

<a name="method-to-rfc3339-string"></a>
#### `toRfc3339String(): string`

Formate la date selon `DATE_RFC3339`.

<a name="method-today"></a>
#### `Date::today(DateTimeZone|string|null $timezone = null, ?string $format = null): static|string`

Retourne l'instance `Date` du jour courant (ou une chaîne formatée si `$format` est fourni).

<a name="method-tomorrow"></a>
#### `Date::tomorrow(DateTimeZone|string|null $timezone = null, ?string $format = null): static|string`

Retourne la date de demain (ou une chaîne formatée).

<a name="method-to-time-string"></a>
#### `toTimeString(): string`

Retourne l'heure au format localisé `'HH:mm:ss'`.

<a name="method-to-user-timezone"></a>
#### `toUserTimezone(?string $userTimezone = null): static`

Convertit la date dans `$userTimezone` s'il est non nul, sinon retourne `$this`.

<a name="method-week-of-year"></a>
#### `weekOfYear(): int`

Retourne le numéro de semaine ISO-8601 dans l'année (`1` à `53`).

<a name="method-with-timezone"></a>
#### `withTimezone(DateTimeZone|string $timezone): static`

Retourne une nouvelle instance convertie dans le fuseau horaire `$timezone`.

<a name="method-yesterday"></a>
#### `Date::yesterday(DateTimeZone|string|null $timezone = null, ?string $format = null): static|string`

Retourne la date d'hier (ou une chaîne formatée).

<a name="formatdetector"></a>
## Détection automatique de format (`FormatDetector`)

La classe `BlitzPHP\Utilities\DateTime\FormatDetector` permet d'identifier le format d'une chaîne de date via sa méthode statique `detect(string $dateString): ?string`.

Elle reconnaît notamment :
- **Formats ISO et standards** : `Y-m-d\TH:i:s.uP`, `Y-m-d\TH:i:sP`, `Y-m-d H:i:s.u`, `Y-m-d H:i:s`, `Y-m-d`.
- **Formats américains et européens** : `m/d/Y H:i:s`, `m-d-Y H:i:s`, `m/d/Y`, `m-d-Y`, `d/m/Y H:i:s`, `d.m.Y H:i:s`, `d/m/Y`, `d.m.Y` (avec heuristique de désambiguïsation jour/mois sur les dates avec `/`).
- **Formats spéciaux** : `Ymd`, `D, d M Y H:i:s O` (RFC 2822), `U` (timestamp UNIX sur 10 chiffres), `U.u` (timestamp avec microsecondes).

```php
use BlitzPHP\Utilities\DateTime\FormatDetector;

FormatDetector::detect('2025-08-15 14:30:00'); // 'Y-m-d H:i:s'
FormatDetector::detect('25/12/2025');          // 'd/m/Y'
FormatDetector::detect('12/25/2025');          // 'm/d/Y'
FormatDetector::detect('1735689600');          // 'U'
```

<a name="holiday"></a>
## Gestion des jours fériés (`Holiday`)

La classe `BlitzPHP\Utilities\DateTime\Holiday` gère le calcul et la vérification des jours fériés. Elle intègre des définitions par défaut pour la France (`FR`), le Cameroun (`CM`) et les États-Unis (`US`).

<a name="verifier-un-jour-ferie"></a>
### Vérifier si une date est fériée

```php
use BlitzPHP\Utilities\DateTime\Date;
use BlitzPHP\Utilities\DateTime\Holiday;

$date = Date::create('2025-07-14', 'Europe/Paris', 'fr_FR');

Holiday::isHoliday($date, 'FR'); // true
$date->isHoliday('FR');          // true (raccourci sur Date)
```

Si `$countryCode` est `null`, `Holiday` déduit le code pays depuis la locale de l'instance `Date` (ex. `fr_FR` → `FR`), ou utilise `'FR'` par défaut.

<a name="lister-les-jours-feries-sur-une-periode"></a>
### Lister les jours fériés sur une période

`Holiday::getHolidaysInPeriod(Date $start, Date $end, ?string $countryCode = null): array` retourne la liste des dates fériées (format `'Y-m-d'`) comprises entre `$start` et `$end` inclus :

```php
$holidays = Holiday::getHolidaysInPeriod(
    Date::create('2025-01-01'),
    Date::create('2025-12-31'),
    'FR'
);
```

<a name="definir-des-jours-feries-personnalises"></a>
### Définir des jours fériés personnalisés

`Holiday::setHolidays(string $countryCode, array $holidays): void` permet de définir ou remplacer les règles d'un pays. Trois syntaxes de règles sont prises en charge :
- **Date fixe** : `'MM-DD'` (ex. `'07-04'`).
- **Date relative à Pâques** : `'easter'`, `'easter + N'` ou `'easter - N'` (ex. `'easter + 1'` pour le lundi de Pâques).
- **Nième jour de semaine d'un mois** : `'nth_weekday:weekday:n:month'` (ex. `'nth_weekday:monday:3:january'` ou `n = -1` pour le dernier jour de semaine du mois).

```php
Holiday::setHolidays('CA', [
    'new_year'   => '01-01',
    'good_friday'=> 'easter - 2',
    'canada_day' => '07-01',
    'labour_day' => 'nth_weekday:monday:1:september',
]);
```
