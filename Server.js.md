Door de workshop van docent over EJS ben ik mijn project gaan maken met EJS.

```js
// Fetch data Chat GPT
async function fetchData() {
  try {
    const koreaData = await readFile('./public/data/korea.json');
    const chinaData = await readFile('./public/data/china.json');
    const japanData = await readFile('./public/data/japan.json');

    // Combine the data from all JSON files into a single array or object
    const combinedData = {
        korea: JSON.parse(koreaData),
        china: JSON.parse(chinaData),
        japan: JSON.parse(japanData)
    };
```
In de functie fetchdata worden de JSON-files gelezen. 
Vervolgens wordt er een nieuwe variable aangemaakt: combineddata. Van elk land wordt weergegeven met zijn data. Het bevat een JS-object dat is geparset van een JSON-data file. JSON.parse() is er om JSON formatted tekst te vertalen naar en JS-object. 

```js
    // Get only the food from combinedData
    // Zie prompts: https://chemical-bunny-323.notion.site/Chat-GPT-Documentatie-d93ea570990b4754bec559e9bfcc2217#a43f8e45789046b3bb341ba1de471d12
    const onlyFoodData = [];
    Object.keys(combinedData).forEach(item => {
      const itemData = combinedData[item];
      const itemDataArray = itemData.d;

      onlyFoodData.push(...itemDataArray);
    });
```
Van de combined JSON-file wil ik nu alleen het stukje data hebben die ik wil. Want in de originele dataset is er een object genaamd d met de data die ik wil hebben. Zo zijn er ook andere objecten in de dataset met onnodige info. Dus ik wil het overzichtelijker maken.

Er wordt en lege array aangemaakt: onlyfooddata. Dan met Object.keys en foreach wordt door de data heen gelopen. Voor elke item (land) wordt de goede data opgehaald en toegevoegd aan de itemdata. In de nieuwe variable itemdataarray wordt er gezocht in de itemdata naar de d object. Als laatste wordt alle data die in de d objecten staan in onlyfooddata gepusht met de spread operator … en de push methode. 

```js
    // Convert id from string to number
    // Zie prompts: https://chemical-bunny-323.notion.site/Chat-GPT-Documentatie-d93ea570990b4754bec559e9bfcc2217#a43f8e45789046b3bb341ba1de471d12
    const changeId = onlyFoodData.map(item => {
      return {
        ...item,
        id: parseInt(item.id, 10) // Parse id to number
      };
    }).sort((a, b) => a.id - b.id); // Sort, Zie prompts: https://chemical-bunny-323.notion.site/Chat-GPT-Documentatie-d93ea570990b4754bec559e9bfcc2217#29c2ce5ffaf14cf3bad06a80e652691d

    console.log(changeId);
    return changeId; // Return the array with parsed ids

    } catch (error) {
      throw error;
    }
}

```
De id’s van elk item is in een string. Ik wil die als nummer hebben, zodat ik de data kan sorteren op nummer van klein naar groot. Want als ik dat niet doe, wordt de data getoond op land. 

Er wordt door de onlyfooddata gemapt. Alle elementen worden gekopieerd in een nieuw object met …item en wordt de id verandert naar een nummer door parseint.

Daarna wordt de data gesorteerd met de sort methode. Door a,b wordt de id vergeleken van 2 objecten. JS weet dat de b na de a komt dus hij weet dan dat ik het moet doen van klein naar groot. Want alfabet leest je van links naar rechts en tellen ook dus dan weet hij 1,2. 
```js
// Add Country information
        const addCountry = changeId.map(item => {
            let country;
            if (item.Title.toLowerCase().includes("korea")) {
                country = "Korea";
            } else if (item.Title.toLowerCase().includes("japan")) {
                country = "Japan";
            } else if (item.Title.toLowerCase().includes("chinese")) {
                country = "China";
            }
            return {
                ...item,
                Country: country
            };
        });
```
Hier maak ik een nieuwe array en dan gaat hij van de vorige changeid variable een for each doen en kijkt hij naar Title van elk item of hij het woord korea, japan of chinese tegenkomt. toLowercase is er voor om alle titles naar kleine letters te veranderen voor beter zoeken, omdat korea anders is dan Korea. Als hij korea heeft gezien in de title, pusht hij dat item in de nieuwe array met een nieuw item toe: Country met een nieuwe string. Dat doet hij dus voor al de 3 landen. 
```js
/ Filter top 3 items
        const top3 = addCountry.filter(item => {
            return (
                item.Title.includes("Chinese Broccoli With Soy Paste") ||
                item.Title.includes("Korean Fried Chicken") ||
                item.Title.includes("Good Luck Beef and Korean Rice Cake Soup (Tteokguk)")
            );
        });
```
Een beetje van de vorige uitleg code doet deze code bijna precies hetzelfde. Hij kijkt of de Titles de titels hebben die staat in de string en dan stopt hij alleen die 3 in een nieuwe array. 
```js
// Zie prompts: https://chemical-bunny-323.notion.site/Chat-GPT-Documentatie-d93ea570990b4754bec559e9bfcc2217#c241f811bf5f46e5850dbfca926e628a
const fs = require('fs');
const path = require('path');

async function readFile(filePath) {
    return new Promise((resolve, reject) => {
        fs.readFile(filePath, 'utf8', (err, data) => {
            if (err) {
                reject(err);
            } else {
                resolve(data);
            }
        });
    });
}
```
Deze code is er voor dat de paden naar de data goed worden gelezen. En dat je er vervolgens ook iets mee kunt in de rest van de code. 

```js
// Filteren op Country met URL
// Zie prompts: https://chemical-bunny-323.notion.site/Chat-GPT-Documentatie-d93ea570990b4754bec559e9bfcc2217#b44bf72ac5ed4c23bbce69e9ec82b7e5
app.get('/gerechten', async function(req, res) {
    try {
        const { country } = req.query; // Extract the country query parameter
        let filteredData;

        // Fetch and filter data based on the selected country if the country query parameter exists
        if (country) {
            const { addCountry } = await fetchData();
            filteredData = addCountry.filter(item => item.Country === country);
        } else {
            // If no country is selected, fetch all data
            const { addCountry } = await fetchData(); // Corrected destructuring
            filteredData = addCountry;
        }

        // Render the page with the filtered or normal data
        res.render('pages/food', {
            addCountry: filteredData
        });
    } catch (error) {
        console.error(error);
        res.status(500).send('Error fetching data');
    }
});
```
Deze code is ervoor om te kijken naar parameter op landen. Dan wordt de data gefilterd op landen. 

const { country } = req.query, hier wordt de waarde van de queryparameter country gerequest. In de feiltereddata variable wordt de data opgeslagen van de bepaalde landen. Let wordt hier gebruikt, dus zo kan de data van Korea, Japan of China in die variable worden gestopt. 

Met de if wordt er gekeken of er een specifiek land is opgegeven. Als dat zo is, wordt de data opgehaald van de addcountry variable. In de filtereddata wordt gefiltert op de juiste Country. Als er geen specifiek land is aangegeven, dan wordt de hele data meegegeven. 