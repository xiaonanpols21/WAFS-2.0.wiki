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
// Add Country
    // Zie prompts: https://chemical-bunny-323.notion.site/Chat-GPT-Documentatie-d93ea570990b4754bec559e9bfcc2217#a0daa7e8785b49b0a24cafc58861c960
    const addCountry = [];
    changeId.forEach(item => {
    if (item.Title.toLowerCase().includes("korea")) {
        addCountry.push({
        ...item,
        Country: "Korea"
        });
    } else if (item.Title.toLowerCase().includes("japan")) {
        addCountry.push({
        ...item,
        Country: "Japan"
        });
    } else if (item.Title.toLowerCase().includes("chinese")) {
        addCountry.push({
        ...item,
        Country: "China"
        });
    } else {
        addCountry.push(item);
    }
    });
```
Hier maak ik een nieuwe array en dan gaat hij van de vorige changeid variable een for each doen en kijkt hij naar Title van elk item of hij het woord korea, japan of chinese tegenkomt. toLowercase is er voor om alle titles naar kleine letters te veranderen voor beter zoeken, omdat korea anders is dan Korea. Als hij korea heeft gezien in de title, pusht hij dat item in de nieuwe array met een nieuw item toe: Country met een nieuwe string. Dat doet hij dus voor al de 3 landen. En als hij niet een object ziet met 1 van die 3 landen dan pusht hij evengoed die item in de nieuwe array. 
```js
    // Xiao's top 3
    const top3 = []
    addCountry.forEach(item => {
        if (item.Title.includes("Chinese Broccoli With Soy Paste")) {
            top3.push({
            ...item,
            });
        } else if (item.Title.includes("Korean Fried Chicken")) {
            top3.push({
                ...item,
            });
        } else if (item.Title.includes("Good Luck Beef and Korean Rice Cake Soup (Tteokguk)")) {
            top3.push({
                ...item,
            });
        }
    })
```
Vanuit de vorige uitleg doet deze code precies hetzelfde, maar dan moet hij alleen opnieuw het item pushen naar een nieuwe array en verder niets. 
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

