# Project Core Logic: Training and API Inference

This document contains the direct, technical, and factual explanation of the machine learning pipeline and backend API for your plant disease detection project. It is broken down into how the model learns (Training) and how it serves predictions (Inference API).

---

## PART 1: Model Training (`ml/train_efficientnet.py`)

### 1. Base Model & Customization
* **Transfer Learning:** The project uses `EfficientNet-B0` from PyTorch (`torchvision.models`), pre-trained on millions of general images.
* **Customization:** The original classification layer (which predicts 1,000 general categories) is stripped out. It is replaced with a new `nn.Linear` layer specifically outputting **18 classes**, matching the exact intersection of folders found in both the `train` and `valid` datasets.

### 2. Activation Functions
* **Hidden Layer Activation (SiLU / Swish):** Used internally by the EfficientNet architecture to allow the network to learn complex, non-linear relationships (pattern recognition for diseases).
* **Output Activation (Softmax):** Applied during inference. The raw outputs of the model (logits) are unconstrained numbers. Softmax converts these raw scores into a probability distribution ranging from 0.0 to 1.0, ensuring the sum of all 18 shape values equals exactly 1.0 (100%).
  * **Expression:** $p_i = \frac{e^{z_i}}{\sum_{j=1}^{C} e^{z_j}}$
  *(Where $p_i$ is probability, $z_i$ is the raw logit score, and $C$ is 18).*

### 3. Loss Function & Optimizer
* **Cross-Entropy Loss:** Used to measure the error between the model’s predicted probabilities and the actual correct label.
  * **Expression:** $L = -\sum_{i=1}^{C} y_i \log(p_i)$
* **Label Smoothing:** Set to `0.1`. Instead of targeting a 100% confidence array `[1.0, 0, 0]`, the model targets a smoothed array `[0.9, 0.05, 0.05]`. This prevents the model from becoming overconfident and improves generalization to new images.
* **Optimizer (AdamW):** Computes gradients and updates the network weights using decoupled weight decay to prevent overfitting. It operates with a Cosine Annealing Learning Rate scheduler (`CosineAnnealingLR`) to gradually adjust step size.

### 4. Epochs & Early Stopping
* **Epochs:** Hardcoded to run for `--epochs 20`. An epoch ensures the model has processed every training image exactly once.
* **Validation Check:** At the end of every epoch, the script evaluates the model on the `valid` dataset. If the accuracy surpasses the previous best, it saves the weights to `artifacts/best_model.pt` and logs the metrics. (Based on your `metrics.json`, the absolute highest validation accuracy of 99.98% was reached at **Epoch 5**).
* **Early Stopping:** Configured with `patience = 5`. If validation accuracy fails to improve for 5 consecutive epochs, a `wait` counter hits 5, breaking the loop automatically (`"Early stopping triggered"`) to prevent overfitting.

---

## PART 2: Backend API & Inference (`ml/api_server.py`)

### 1. Server Setup & Configurations
* **Framework:** Runs a `Flask` HTTP web server. `CORS` is enabled to allow the React Native mobile app to communicate with this backend across the local network.
* **Healthcheck Filter:** Intercepts continuous `/health` pings from the mobile app and drops them from the terminal logs so the console remains strictly for debugging real requests.
* **Rejection Thresholds:** 
  * `MIN_CONFIDENCE = 0.60`: The model must be $\geq$ 60% sure of its top guess.
  * `MIN_TOP2_MARGIN = 0.12`: The percentage gap between the #1 guess and #2 guess must be $\geq$ 12%.

### 2. Loading the AI Model into Memory
* **Initialization Check:** Detects GPU (`cuda`) availability, defaulting to CPU if none exists. Resolves the absolute path to `artifacts/best_model.pt`.
* **Model Reconstruction:** Rebuilds the blank `efficientnet_b0` architecture, modifies the output layer to 18 classes, and calls `self.model.load_state_dict()` to inject the trained weights. 
* **Evaluation Mode:** Calls `self.model.eval()` to lock the network weights, disabling learning updates for static inference.
* **Transformation Pipeline:** Forces a specific sequence for every incoming image: `Resize((224, 224))` $\rightarrow$ `ToTensor()` $\rightarrow$ `Normalize()` using standard RGB means `[0.485, 0.456, 0.406]` and standard deviations `[0.229, 0.224, 0.225]`.

### 3. The Core Prediction Logic
* **Data Prep:** Forces image into RGB mode (stripping alpha channels). Applies the transformation pipeline and adds `.unsqueeze(0)` to convert the single image into a PyTorch batch tensor.
* **Inference Loop:** Uses the context manager `with torch.no_grad():` to temporarily disable gradient calculation, saving memory and accelerating execution.
* **Extraction:** Passes the tensor through the model to retrieve logits. Applies `F.softmax` across dimension 1. Uses `torch.max` to select the highest probability and `torch.topk(probs, 3)` to prepare alternatives for the payload.

### 4. Out-of-Distribution (OOD) Rejection
* **Margin Check:** Subtracts the Top 2 probabilities to calculate `top2_margin`.
* **Override Logic:** If `confidence_score < 0.60` OR `top2_margin < 0.12`, the prediction is flagged. The API completely ignores the model's highest guess, overrides the response with `is_non_plant = True`, and returns *"Not a plant / unclear image"* to the mobile app.

### 5. API Endpoints
* **`GET /health`:** Lightweight endpoint responding with `{"status": "ok"}`. The React Native app's `ConnectivityContext.tsx` hits this every 2.5 seconds to establish local connection state.
* **`POST /predict`:** Main ingress. Accepts either a standard cross-platform file upload OR a JSON payload containing a Base64-encoded string (the active method used by your `FindDiseaseScreen.tsx`). Decodes the string back into binary bytes, runs the `predict()` function, and returns the JSON payload.
* **`GET /classes`:** Utility endpoint providing all 18 mapped strings.
* **Binding:** Executes `app.run(host='0.0.0.0', port=5000)`. Binding to `0.0.0.0` rather than `localhost` exposes the Flask application to your physical WiFi router's DHCP pool, permitting the external mobile devices/emulators to route requests directly to the Python backend.