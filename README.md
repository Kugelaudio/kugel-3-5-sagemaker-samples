# Kugel 3.5: Text to Speech on Amazon SageMaker

Kugel 3.5 turns text into natural speech for live calls and recordings. It runs on a GPU endpoint in your own AWS account.

This repository has the sample files for the product on AWS Marketplace.

| File | What it is |
|---|---|
| [kugel-3-5-sagemaker.ipynb](kugel-3-5-sagemaker.ipynb) | Creates a GPU endpoint, speaks one text, runs one batch job and deletes what it created |
| [samples/real-time-input.json](samples/real-time-input.json) | Sample input for an endpoint |
| [samples/real-time-output.pcm](samples/real-time-output.pcm) | The audio for it |
| [samples/batch-input](samples/batch-input) and [samples/batch-output](samples/batch-output) | Sample input and output for a batch job, one request per file |
| [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) | Third-party notices and licence texts for the software in the product |

## Input and output

- **Input:** one JSON object per request with `text`, `language` and `voice_id`. Content type `application/json`.
- **Output:** raw audio, mono, 16-bit PCM, 24 kHz, without a file header. The notebook saves it as a WAV file.

## Setup help

- **Instance type:** `ml.g6e.2xlarge`. You need a SageMaker quota of at least one for endpoints, and one for batch jobs if you use them.
- **Package ARN:** after you subscribe, open the product's launch page on AWS Marketplace and choose **AWS command line interface (CLI)**. Use the ARN for your region.
- **`InsufficientInstanceCapacity`:** AWS has no free GPU instance at that moment. Try again later or use another region.

## Price

Live endpoints cost $0.001 per second of generated audio. Batch jobs cost $131 per instance hour. AWS charges you separately for the instance.

## Support

hello@elbic.com

## License

The notebook is under the [MIT License](LICENSE). The product has its own terms: see the [notices](THIRD_PARTY_NOTICES.txt) and the product page on AWS Marketplace.
