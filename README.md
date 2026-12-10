# prg3 

# Step 1: Check Python and Google Cloud SDK
python3 --version
gcloud --version

# Step 2: Create project folder
mkdir -p App
cd App

# Step 3: Create main.py
cat > main.py <<'EOF'
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
EOF

# Step 4: Create app.yaml
cat > app.yaml <<'EOF'
runtime: python312
entrypoint: python3 main.py

instance_class: F1

automatic_scaling:
  min_instances: 0
  max_instances: 2
EOF

# Step 5: Create requirements.txt
echo "Flask==3.1.0" > requirements.txt

# Step 6: Install Flask
pip install -r requirements.txt

# Step 7: Run the application
python3 main.py
