# Practical 1: Text-to-Speech Using IBM Watson

## Objective

To convert written text into spoken audio using the IBM Watson Text-to-Speech service available on IBM Cloud.

## Technology Used

- IBM Watson Text-to-Speech
- IBM Cloud
- REST API
- cURL
- Windows CMD

## Project Files

| File | Description |
|---|---|
| `input.txt` | Contains the input text. |
| `tts-command.txt` | Contains the cURL command used to generate speech. |
| `hello_world.ogg` | Generated audio file in OGG format. |

## Working Process

1. Created a Text-to-Speech service on IBM Cloud.
2. Obtained the API key and service URL.
3. Stored the credentials in the root `.env` file.
4. Prepared the input text.
5. Used the cURL command to send a request to the IBM Watson API.
6. Received the generated audio as an OGG file.

## API Command

The actual command used for this practical is saved in `tts-command.txt`.

It uses the following API endpoint:

```text
/v1/synthesize?voice=en-US_AllisonV3Voice
```

The command sends text in JSON format and saves the generated speech as `hello_world.ogg`.

## How to Run

**Step 1:** Open CMD in the main project folder.

**Step 2:** Load the environment variables from `.env`:

```cmd
for /f "usebackq tokens=1,* delims==" %A in (".env") do set "%A=%B"
```

**Step 3:** Navigate to the Text-to-Speech folder:

```cmd
cd /d 01-Text-to-Speech
```

**Step 4:** Execute the command stored in `tts-command.txt`.

Make sure the API key and service URL are correctly configured before running the command.

## Output

The generated audio file is:

`hello_world.ogg`

The file contains the spoken version of the text sent to the IBM Watson Text-to-Speech API.

## Result

Successfully converted text into speech using the IBM Watson Text-to-Speech service and generated an OGG audio file.