# Practical 2: Speech-to-Text Using IBM Watson

## Objective

To convert spoken audio into written text using the IBM Watson Speech-to-Text service available on IBM Cloud.

## Technology Used

- IBM Watson Speech-to-Text
- IBM Cloud
- REST API
- cURL
- Windows CMD

## Project Files

| File | Description |
|---|---|
| `audio-file.flac` | Input audio file. |
| `stt-command.txt` | Contains the cURL command used for speech recognition. |
| `stt-response.json` | Stores the complete response received from IBM Watson. |
| `transcript.txt` | Contains the recognized text. |

## Working Process

1. Created a Speech-to-Text service on IBM Cloud.
2. Obtained the API key and service URL.
3. Stored the credentials in the root `.env` file.
4. Selected an audio file in FLAC format.
5. Used the cURL command to send the audio file to the IBM Watson API.
6. Received the speech recognition response in JSON format.
7. Extracted the recognized transcript and saved it in `transcript.txt`.

## API Command

The actual command used for this practical is saved in `stt-command.txt`.

The API endpoint used is:

```text
/v1/recognize
```

The request sends the audio file using the `audio/flac` content type.

The complete API response is saved in `stt-response.json`.

## Recognized Text

The IBM Watson Speech-to-Text service recognized the following sentence:

> Several tornadoes touched down as a line of severe thunderstorms swept through Colorado on Sunday.

## Recognition Confidence

**94%**

The confidence score represents the API's confidence in its recognition result.

## How to Run

**Step 1:** Open CMD in the main project folder.

**Step 2:** Load the environment variables from `.env`:

```cmd
for /f "usebackq tokens=1,* delims==" %A in (".env") do set "%A=%B"
```

**Step 3:** Navigate to the Speech-to-Text folder:

```cmd
cd /d 02-Speech-to-Text
```

**Step 4:** Execute the command stored in `stt-command.txt`.

Make sure the input audio file exists and the IBM API credentials and service URL are correctly configured.

## Output

The practical produces two important output files:

- `stt-response.json` – Complete response from the IBM Watson API.
- `transcript.txt` – Recognized speech in text format.

## Result

Successfully converted speech from an audio file into written text using the IBM Watson Speech-to-Text service. The API returned a recognition confidence score of 94%.