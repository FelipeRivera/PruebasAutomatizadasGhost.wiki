# Generación de datos aPriori

Para la generación de datos a-priori se utilizó una API de Mockaroo la cual tenía como schema una base de datos que retornaba 1 de 3 valores predeterminados por fila. Esta data es jalada por Kraken cada vez que va a ejecutar los escenarios y el JSON generado por Mockaroo es sobrescrito al `properties.json` de Kraken.
## Shema aPriori
![Screenshot 2024-05-15 at 9 31 38 PM](https://github.com/FelipeRivera/PruebasAutomatizadasGhost/assets/13543161/23b8a8df-6fad-4c03-af59-9da830716696)
## API aPriori
https://my.api.mockaroo.com/base.json?key=db3b3f50
## JSON aPriori
![Screenshot 2024-05-15 at 9 33 04 PM](https://github.com/FelipeRivera/PruebasAutomatizadasGhost/assets/13543161/8a9d2d6b-d8f4-4b25-9dd4-90681bdbefa5)
## Integración Kraken
#### El link de la API se encuentra en el properties.json
<img width="597" alt="Screenshot 2024-05-15 at 9 33 56 PM" src="https://github.com/FelipeRivera/PruebasAutomatizadasGhost/assets/13543161/1a5221ca-12bc-424f-8772-2eb1d5687efe">

#### Invocación utilizando Gherkin
<img width="862" alt="Screenshot 2024-05-15 at 9 34 42 PM" src="https://github.com/FelipeRivera/PruebasAutomatizadasGhost/assets/13543161/be81bb7e-a69d-4e8b-a77c-5f14fd6c8410">

#### Este código jala el JSON de la API seleccionada y sobreescribe el properties.json de kraken. 
```javascript
const https = require('https');
const path = require('path');
const fs = require('fs');
const filePath = path.join(process.cwd(), 'properties.json');

function fetchJsonFromUrl(url) {
    return new Promise((resolve, reject) => {
        https.get(url, (response) => {
            let data = '';
            response.on('data', (chunk) => {
                data += chunk;
            });
            response.on('end', () => {
                try {
                    const jsonData = JSON.parse(data);
                    resolve(jsonData);
                } catch (error) {
                    reject('Error parsing JSON data: ' + error.message);
                }
            });
        }).on('error', (error) => {
            reject('Error fetching data: ' + error.message);
        });
    });
}

async function updatePropertiesFile(url) {
    try {
        const newData = await fetchJsonFromUrl(url);
        let existingData;
        try {
            const fileContent = fs.readFileSync(filePath, 'utf8');
            existingData = JSON.parse(fileContent);
        } catch (error) {
            throw new Error('Error reading properties.json file: ' + error.message);
        }
        for (const key in newData) {
            if (newData.hasOwnProperty(key)) {
                existingData[key] = newData[key];
            }
        }
        fs.writeFileSync(filePath, JSON.stringify(existingData, null, 2));
        console.log('Data successfully updated in properties.json.');
    } catch (error) {
        console.error('An error occurred:', error);
    }
}

Given('I fetch the testing data {kraken-string}', async function (url) {
    await updatePropertiesFile(url);
});

#### Cada vez que se corren los escenarios, Mockaroo retorna una combinación diferente del JSON permitiendo alternar en los valores ya determinados. 