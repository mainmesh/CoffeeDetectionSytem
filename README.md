# CoffeeDetectionSytem (minimal Django skeleton)

Local setup (recommended inside a virtualenv):

```bash
pip install -r requirements.txt
export DATABASE_URL=postgres://user:pass@host:5432/dbname   # optional
python manage.py makemigrations detection
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Uploaded images will be stored under the `media/` folder. Ensure `detection` app is present (it is included in `INSTALLED_APPS`).

Retraining and evaluation
-------------------------

After you prepare `dataset/train/<class>/` and `dataset/val/<class>/`, run training:

```bash
pip install -r requirements.txt
python train.py --data-dir dataset --model-dir models --epochs 20 --batch-size 8 --image-size 224 --fine-tune-epochs 8
```

Then evaluate the saved model:

```bash
python tools/evaluate.py --data-dir dataset --model-dir models --image-size 224 --batch-size 16
```

The evaluation outputs are written to `models/eval_report.json` and `models/confusion_matrix.json`.

You can also view the report in the web UI (staff users only) at:

- http://127.0.0.1:8000/admin/eval/

If you want me to run a training run with your dataset here, confirm that the dataset is uploaded to this workspace and how many images you have per class. Training on CPU can be slow; I recommend running locally if possible.
