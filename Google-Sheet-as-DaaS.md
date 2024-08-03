* [GCP - create credentials](https://developers.google.com/workspace/guides/create-credentials)
* [GCP - Oauth2 - sequence](https://developers.google.com/identity/protocols/oauth2)
* [GCP - API Key usage)[https://cloud.google.com/docs/authentication/api-keys#rest_2]
* Chat GPT sample
```js
// Load the service account key JSON file.
const KEYFILEPATH = path.join(__dirname, 'path/to/your/service-account-file.json');
const SCOPES = ['https://www.googleapis.com/auth/spreadsheets'];

// Create an authenticated Google client.
const auth = new google.auth.GoogleAuth({
  keyFile: KEYFILEPATH,
  scopes: SCOPES,
});

// Define the ID of the spreadsheet and the range of data to insert.
const spreadsheetId = 'YOUR_SPREADSHEET_ID';
const range = 'Sheet1!A1:D1';

// Define the values to be inserted.
const values = [
  ['Value1', 'Value2', 'Value3', 'Value4'],
];

// Create the resource object.
const resource = {
  values,
};

// Insert values into the spreadsheet.
async function insertValues() {
  const authClient = await auth.getClient();
  const request = {
    spreadsheetId,
    range,
    valueInputOption: 'RAW',
    resource,
    auth: authClient,
  };

  try {
    const response = await sheets.spreadsheets.values.append(request);
    console.log(`${response.data.updates.updatedCells} cells appended.`);
  } catch (err) {
    console.error('Error inserting values:', err);
  }
}

insertValues();
```