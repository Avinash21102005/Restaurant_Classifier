# Restaurant Review Classifier

## Setup

1.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

2.  **Train the Model**
    This will generate `model.pkl` and `vectorizer.pkl`.
    ```bash
    python train_model.py
    ```

## Running the Application

1.  **Start the Server**
    ```bash
    python app.py
    ```

2.  **Access the UI**
    Open your browser and navigate to:
    [http://localhost:5000](http://localhost:5000)

## API Usage

You can also use the API directly:

**Endpoint:** `/predict`
**Method:** `POST`
**Body:**
```json
{
  "text": "The food was amazing but the service was slow."
}
```
