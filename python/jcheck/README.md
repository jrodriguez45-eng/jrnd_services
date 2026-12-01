./.venv/Scripts/activate

python
import torch
torch.cuda.is_available()
exit()

check:
mlflow ui

Update the requirements list:
pip freeze > requirements.txt 