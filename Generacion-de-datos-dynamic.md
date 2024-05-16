# Generación de datos Dynamic

Para la generación de datos dynamic se utilizó una API de Mockaroo la cual tenía como schema una base de datos que retorna naughty strings aleatorios por cada fila. Esta data es jalada por Kraken cada vez que va a ejecutar los escenarios y el JSON generado por Mockaroo es sobrescrito al `properties.json` de Kraken.
## Shema dynamic
![Screenshot 2024-05-15 at 9 54 51 PM](https://github.com/FelipeRivera/PruebasAutomatizadasGhost/assets/13543161/89e8ce71-63be-407d-b216-95738e2ba5d9)
## API dynamic
https://my.api.mockaroo.com/kraken.json?key=db3b3f50
## JSON dynamic
![Screenshot 2024-05-15 at 9 55 38 PM](https://github.com/FelipeRivera/PruebasAutomatizadasGhost/assets/13543161/fea812f1-eea3-4e7a-ab75-a35c45bf3b5b)
## Integración Kraken
#### El link de la API se encuentra en el properties.json
<img width="641" alt="Screenshot 2024-05-15 at 9 56 21 PM" src="https://github.com/FelipeRivera/PruebasAutomatizadasGhost/assets/13543161/a29a64d8-7985-4879-8377-b4dde9fbef65">

#### Invocación utilizando Gherkin
<img width="855" alt="Screenshot 2024-05-15 at 9 57 10 PM" src="https://github.com/FelipeRivera/PruebasAutomatizadasGhost/assets/13543161/b1e9ce8a-2af1-4ebd-a33a-b72bf5ac8878">

#### Cada vez que se corren los escenarios, Mockaroo retorna una combinación diferente del JSON.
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