# Bouwen

## Oude versie van vorige sprint

![image](https://github.com/Demivdm/final-sprint-PGT/assets/112861166/80cb21aa-1b89-4fb5-a462-31bd21c861fd)

Dit is het deel van de filter wat ik heb besloten om te bouwen zodat het ook tags op de homepage kan filteren, en niet alleen binnen het eigen component. Ik heb hier gewerkt met checkboxes omdat ik dacht dat het makkelijker zou zijn bij het maken van de functionaliteit van de filter. Echter, liep ik tegen een aantal dingen aan. Checkboxes zijn qua styling en posititie moeilijk te manipuleren. Daarbij kan het voor de gebruiker met een muis erg lastig zijn om precies de checkbox aan te vinken. Vooral omdat je op de tekst zelf niet kon klikken om de tag te selecteren. Daarom heb ik besloten de filter te herbouwen aangezien er in de laatste versie de filter niet (goed) werkte en niet heel toegankelijk was.

```js
//   headfiltertags zijn alleen de tags die het id uit de array bevatten
	const headerFilterTags = data.tag.filter((tag) => headerTagIds.includes(tag.id));
//   lege array om de geselcteerde tags in te stoppen
	let selectedTags = [];
// alle werkenvormen zodat ze standaard aan kunnen staan
	let alleWerkvormen = data.workform;
// alle werkvormen maar krijgen later een check of ze aangeklikt zijn of niet
	let displayedWerkvormen = alleWerkvormen;

// functie voor de afhandeling van de checkbox
	function handleCheckboxChange(event) {
		// een variabele met daarin de gebinde waarden van de tags
	  const { checked, value } = event.target;
//   als de checkbox checked is dan wordt alleen de waarde van de geselecteerde tag gepusht
	  if (checked) {
		selectedTags.push(value);
	  } else {
// als de checkbox niet gecheckt is dan wordt de waarde van de tag niet getoond
		selectedTags = selectedTags.filter(tag => tag !== value);
	  }
	//   dit is een functie die de staat van de werkvorm update

	  updateDisplayedWerkvormen();
	}

	// de functie wordt hier aangemaakt
	function updateDisplayedWerkvormen() {
		// als de tag niks bevat dan worden alle werkvormen getoond
	  if (selectedTags.length === 0) {
		displayedWerkvormen = alleWerkvormen;
	  } else {
		// als de tag iets bevat dan wordt de functie filterWerkvormen aangeroepen
		displayedWerkvormen = filterWerkvormen();
	  }
	}
//   deze functie laat alleen de tags zien wanneer ze een tagtitel bevatten
	function isTagSelected(tagTitle) {
	  return selectedTags.includes(tagTitle);
	}
//   dit is de functie om de werkvormen te filteren
	function filterWerkvormen() {
		// wanneer de tags leeg zijn dan worden alle werkvormen getoond
	  if (selectedTags.length === 0) {
		return alleWerkvormen;
	  } else {
		// anders worden alle werkvormen gefilterd, er wordt gekeken of de werkvorm een tag heeft
		// de werkvorm met de geselecteerd tag titel wordt teruggestuurd
		return alleWerkvormen.filter(werkvorm => {
		  return werkvorm.tags.some(tag => selectedTags.includes(tag.titel));
		});
	  }
	}

	// dit is de functie om te laten zien hoeveel werkvormen met die tag er zijn
	 function werkvormenCount(tagTitel) {
	// hier wordt gecheckt van de gefilterde werkvormen hoeveel er een tag titel bevatten.
    return filterWerkvormen().filter(werkvorm => werkvorm.tags.some(tag => tag.titel === tagTitel)).length;
  }

  </script>



  <div class="tag" id="mega-menu">
	<form method="get" action="/">
	  <fieldset>
		<button bind:this={searchInput} type="submit">
		  <svg xmlns="http://www.w3.org/2000/svg" class="icon icon-tabler icon-tabler-search" width="24" height="24" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M10 10m-7 0a7 7 0 1 0 14 0a7 7 0 1 0 -14 0" /><path d="M21 21l-6 -6" /></svg>
		  zoeken
		</button>
		<input name="q" type="text" id="search-werkvormen" bind:this={searchInput} />
		<label for="search-werkvormen" hidden>Zoek een werkvorm</label>
	  </form>
	  <ul>
		{#each headerFilterTags as tag}

		<li>
		  <h2>
			<!-- indiviudele tag titel als header tag -->
			{tag.titel}
			<!-- waarom staat het tussen gewone haakjes -->
			<!-- hier wordt het resultaat van de werkvorm count getoond -->
			({werkvormenCount(tag.titel)})
			<!-- onchange voor de afhandeling van de checkbox -->
			<!-- checked is een soort bind zodat er gezien wordt dat de tagtitel wordt geselecteerd -->
			<input
			  type="checkbox"
			  on:change={handleCheckboxChange}
			  checked={isTagSelected(tag.titel)}
			  value={tag.titel}
			/>
		  </h2>
		</li>
	  {/each}

	</ul>

	  <ul>
		{#each data.tag as tag}

		{#if !headerTagIds.includes(tag.id)}
		<!-- als dat niet zo is worden de tags getoond -->
		  <li>
			{tag.titel}
			({werkvormenCount(tag.titel)})
			<input
			  type="checkbox"
			  on:change={handleCheckboxChange}
			  checked={isTagSelected(tag.titel)}
			  value={tag.titel}
			/>
		  </li>
		{/if}
	  {/each}
	  </ul>

```

## Poging tot verbeterde filter

![image](https://github.com/Demivdm/final-sprint-PGT/assets/112861166/2590fa4f-3827-416a-99f8-554df0b36d4c)

Deze keer had ik besloten om te werken met reactive states zodat de filter wel over componenten heen zou kunnen filteren. De filter werkte niet omdat ik zelf een variabel met filteredworkforms had aangemaakt, maar dan voegt het niet toe aan de globale variabele waar workform in zit

```js
	$: filteredWorkforms =
		data.workform &&
		data.workform.filter((workform) => {
			return (
				selectedTag === workform.tag?.title ||
				(workform.tag && workform.tag.some((tag) => tag.title === selectedTag))
			);
		});
```
Daarom heb ik filteredWorkforms naar filteredwerkvormen veranderd zodat het toe zou voegen aan de bestaande werkvorm functie

```js
	$: filteredWerkvormen =
		data.workform &&
		data.workform.filter((workform) => {
			return (
				selectedTag === workform.tag?.title ||
				(workform.tag && workform.tag.some((tag) => tag.title === selectedTag))
			);
		});
```
functie om de actieve tag te laten zien, standaard staat de button alltags aan zodat alle tags te zien zijn.
```js

	let activeTag = 'allTags'

```
dit is een functie die defineerd dat de active tag in de html wordt verteld dat de active tag de opgehaalde tag is. Dit is wat ik eerst had geprobeerd voordat ik de tags meestuurde en in page.svelte verder defineer.

```js
	function currentTag(tag) {
	      activeTag = tag;
	  }
```
uiteindelijk raakte ik een beetje in de war omdat ik op dit punt selectedtag currenttag en activetag had die allemaal net iets anders deden maar eigenlijk bijna dezelfde functie.

Voordat ik een store gebruikte is dit hoe ik de probeerde om de actieve tag op te slaan in selected tag


```js

	 function currentTag(tag) {
	 
	   $selectedTag.set(tag);

	 }
```

Op een gegeven moment had ik alltags direct in selectedtag staan en de andere tags probeerde ik in het globale variabele currenttags te zetten. Maar toen realiseerde ik me dat het een beetje omslagtig was en ik dan misschien beter de tags direct in selectedtag zou kunnen stoppen.

```js
	
	 $: currentTag = selectedTag;

	 <button
				class:selected-tag={currentTag === tag.title}
				style="border: 2px solid {tag.color};"
				on:click={() => handleTagClick(tag.title)}
			>
				{tag.title}
			</button>
```


> **Andere dingen waar ik tegenaan liep**

> Omdat ik werkvorm binnen het component aanspreek moet het ook meegestuurd worden met het filtercomponent.workform is undefined wanneer het individueel wordt meegegeven. Als ik er een loop van maak dan is workform defined maar wordt workform niet gezien als array en dus kan de filter functie niet worden toegepast.

Vervolgens heb ik een tagStore.js aangemaakt waar ik de tags naartoe stuur. Uiteindelijk kwam ik erachter dat ik selectedTag ook nog in de writable functie moest zetten en dat het geen zin heeft om het direct te gebruiken. Zoals ik hieronder deed.

```js
export const selectedTag = 'allTags';

// functie om de tag aan te passen
export const setTag = (tag) => {
	selectedTag.set(tag);
};
```

Hier heb ik binnen de store een variabele aangemaakt waar alle tags in zitten. Vervolgens heb selectedTag bij allTags gestopt zodat deze meekonden naar de page.svelte. Vervolgens heb ik een functie gemaakt waarbij de geselecteerde tags in een set worden gezet. set() is een functie om de status te updaten.

```js
// tagstore.js
import { writable } from 'svelte/store';

// default tag
const initialTag = 'allTags';

// default tag opgeslagen in selectedtag
export const selectedTag = writable(initialTag);

// functie om de tag aan te passen
export const setTag = (tag) => {
	selectedTag.set(tag);
};

// check of het werkt.
selectedTag.subscribe((value) => {
	console.log('Selected Tag:', value);
});

```
De store is een plek waar ik mijn reactive state kan opslaan. Een soort doos voor een rubikscube. Het systeem detecteert autpmatisch een verandering van de variabele.

## Waar het de mist in is gegaan

De onderstaande code was mijn laatste poging voor ik hulp aan mijn teamgenoten heb gevraagd. Ik had het idee dat ik erg dichtbij was maar ik wist niet goed wat ik verkeerd deed of waarom het niet werkte. Daarom schrijf ik hier een samenvatting over wat er mis is gegaan zodat ik er de volgende keer van kan leren.

Hier probeer ik a.d.v een reactive state alle werkvormen en alle gefilterde werkvormen op te slaan. in allTags zitten alle tags. allTags is wat de gebruiker ziet wanneer ze op de pagina komen. Met some() wordt er gekeken of een van de elementen uit de array overeenkomt met de gegeven conditie. Wat er hier ook niet helemaal goed ging is dat ik op de title probeerde te filteren. In de werkende versie wordt er gebruik gemaakt van de tag.id.

```js
// hier maak ik een globaal variabel aan, waarin ik workform filter
	// er wordt gecheckt of workform bestaat
	// $: filteredWerkvormen =
	// 	data.workform &&
	// 	data.workform.filter((workform) => {
	// 		return (
	// 			allTags === data.tag || // alle tags als default
	// 			(workform.tag && workform.tag.some((tag) => tag.title === allTags))
	// 		);
	// 	});
```
Binnen de page.svelte probeerde ik de value van de tag aan te passen zodat deze zou updaten wanneer er een nieuwe tag aan werd geklikt. Dit bleek later niet nodig want het kon op een makkelijkere manier. Wat ik hier beter had kunnen doen was de setTags die ik al gemaakt had uit de store kunnen halen. Op dit punt ging ik ook teveel dingen door elkaar heen proberen waardoor ik het overzicht begon kwijt te raken.
```js

	 selectedTag.set((value) => {
		selectedTagValue = value;
	});
```
Dit is hoe ik de werkvormen ophaalde en ze probeerde te filteren. Waneer de workform tags een tag.title bevatte dan werd werkvormCard getoond. Ik ben er nog niet helemaal achter waarom dit niet werkte.
```js
 {#each filteredWorkforms as workform}
			<p>WerkvormCard</p>
			{#if workform.tag && workform.tag.some((tag) => selectedTag.includes(tag.title))}
				<WerkvormCard {workform} {data} />
			{/if}
		{/each} 

```
Dit is de werkende versie. 

Eerst wordt $selectedTag uit de store opgehaald. In selectedTag zitten alle tags. Vervolgens is er een lege array aangemaakt die filteredWorkforms heet waar de werkvormen in kunnen worden opgeslagen. In mijn versie ontbrak de lege reactive array. Alle tags haalde ik wel al op en bracht ik ook op de juiste manier naar page.svelte
Daarin is er een lege reactive state?

```js
$: filteredWorkforms = []
	// console.log("Reactive store:", selectedTagValue);

	$: {
		// Check if selectedTag equals allTags or if it is a specific tag
		if ($selectedTag === "allTags") {
			filteredWorkforms = data.workform;
		} else {
			// Get all workforms where tag id is equal to selectedTag
			filteredWorkforms = data.workform.filter(workform => workform.tags.some(tag => tag.tag_id.id === $selectedTag));
			// console.log("Filtered workforms:", filteredWorkforms);
		}
	}
```
Wanneer er meer dan 1 tag in de array zit dan worden de tags getoond. En anders krijgt de gebruiker de test "Geen werkvormen gevonden" te zien. 
```
{#if filteredWorkforms.length > 0}
			{#each filteredWorkforms as workform}
				<WerkvormCard {workform} {data} />
			{/each}
		{:else}
			<p>Geen werkvormen gevonden</p>
		{/if}
```

