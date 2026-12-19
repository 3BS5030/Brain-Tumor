# Brain Tumor MRI Classifier

A Laravel web app that takes an uploaded MRI scan and returns a four-class prediction (glioma, meningioma, no tumor, pituitary) with per-class confidence. Inference runs in a separate Python service: Flask plus PyTorch, calling a small CNN.

## Why it exists

The model comes from a Kaggle training notebook; the comments in `prediction_server.py` say the class and the preprocessing are copied from it unchanged. This repo is the web app built around those weights so that a scan can be uploaded and a result read without touching Python. It is a demo project, not a diagnostic tool, and nothing here has been validated clinically.

## How to run

Prerequisites: PHP 8.2 with Composer, Node 20, Python 3 with pip.

```
composer install
npm install && npm run build
cp .env.example .env && php artisan key:generate
php artisan migrate

pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r app/Infrastructure/Prediction/Python/requirements.txt
python app/Infrastructure/Prediction/Python/prediction_server.py

php artisan serve
```

Start the Python service first: Laravel posts the image to `BRAIN_TUMOR_SERVICE_URL` (default `http://127.0.0.1:5001`) and times out after 120 seconds. Model path, input size and class labels are settings in `config/brain_tumor.php`.

Docker builds both halves into one image and starts them together:

```
docker build -t brain-tumor .
docker run -p 8080:8080 brain-tumor
```

`docker/start.sh` starts the Flask service, waits for its `/health` endpoint, then serves Laravel on port 8080.

## What it does

- Register and log in with Laravel session auth. The interface switches between English and Arabic with the matching RTL layout, and a dark/light toggle is kept in `localStorage`.
- The scan form on `/scan` and `/dashboard` posts a JPG or PNG up to 5 MB to `/predict`, which stores it, sends it to the Python service, and saves the label, the confidence and the full score vector in `prediction_histories`.
- The result panel shows the predicted label, its confidence and a bar per class; the same page lists that user's past predictions.
- The model is `TumorClassifier`, two convolution layers and two linear layers, on 224x224 RGB input normalised with ImageNet mean and standard deviation. The service loads `best_model.pth` as TorchScript, and falls back to loading it as a state dict into `TumorClassifier`.

## State

Works as a demo, unfinished as a product.

- No training script and no dataset in the repo. The weights (`best_model.pth`, about 49 MB) are committed, so the model ships but its training cannot be reproduced from here, and there are no accuracy numbers recorded anywhere in the repo.
- The Python `requirements.txt` lists flask, numpy and pillow only; torch is installed by hand or by the Dockerfile.
- The test suite is Laravel's two default example tests.
- There is no LICENSE file.
- Loose files sit at the repo root: a `grep` file holding a PowerShell error dump, `tree.txt`, and a `__pycache__` directory.
- `.env.example` commits an `APP_KEY` value; treat it as public and generate your own.
