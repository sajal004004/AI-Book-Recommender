# Semantic Book Recommender

A machine learning-powered book recommendation system built using large language models, vector search, and sentiment analysis. This project demonstrates how to create an intelligent recommendation engine that helps readers discover their next favorite book based on semantic similarity and emotional tone.

## 🚀 Features

- **Semantic Search**: Uses OpenAI embeddings and vector similarity to find books with similar content
- **Text Classification**: Automatically categorizes books into Fiction, Non-fiction, Children's Fiction, and Children's Nonfiction
- **Sentiment Analysis**: Analyzes emotional tone of book descriptions (Joy, Surprise, Anger, Fear, Sadness, etc.)
- **Interactive Dashboard**: User-friendly Gradio interface for getting personalized recommendations
- **Category Filtering**: Filter recommendations by book categories
- **Emotional Tone Sorting**: Sort recommendations by desired emotional tone

## 🛠️ Technologies Used

- **Python**: Core programming language
- **LangChain**: Framework for working with large language models
- **OpenAI API**: For generating text embeddings
- **Chroma**: Vector database for similarity search
- **Transformers (Hugging Face)**: For zero-shot classification and sentiment analysis
- **Gradio**: For building the interactive dashboard
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing

## 📊 Dataset

The project uses the "7K Books with Metadata" dataset from Kaggle, which includes:
- Book titles and subtitles
- Authors
- Categories
- Descriptions
- Publication years
- Ratings
- Thumbnails

## 🏗️ Project Structure

```
Book-Recommender/
├── README.md
├── requirements.txt
├── .env                           # API keys (create this file)
├── data-exploration.ipynb         # Initial data exploration and cleaning
├── vector-search.ipynb           # Vector database creation and search
├── text-classification.ipynb     # Book category classification
├── sentiment-analysis.ipynb      # Emotional tone analysis
├── gradio-dashboard.py           # Main dashboard application
├── books_cleaned.csv             # Cleaned dataset
├── books_with_categories.csv     # Dataset with predicted categories
├── books_with_emotions.csv       # Final dataset with emotion scores
├── tagged_description.txt        # Book descriptions for vector search
└── cover-not-found.jpg          # Placeholder for missing book covers
```

## ⚙️ Installation

1. **Clone the repository**:
```bash
git clone https://github.com/your-username/Book-Recommender.git
cd Book-Recommender
```

2. **Install dependencies**:
```bash
pip install -r requirements.txt
```

3. **Set up environment variables**:
Create a `.env` file in the root directory and add your OpenAI API key:
```
OPENAI_API_KEY=your_openai_api_key_here
```

4. **Get OpenAI API access**:
   - Visit [platform.openai.com](https://platform.openai.com)
   - Create an account and add billing information
   - Generate an API key from the API Keys section
   - The embedding model used (text-embedding-ada-002) is relatively inexpensive

## 🚀 Usage

### Running the Dashboard

To start the interactive recommendation dashboard:

```bash
python gradio-dashboard.py
```

This will launch a web interface where you can:
- Enter a description of the type of book you're looking for
- Filter by category (Fiction, Non-fiction, Children's books)
- Sort by emotional tone (Happy, Surprising, Angry, Suspenseful, Sad)

### Working with Jupyter Notebooks

The project includes several notebooks for understanding the development process:

1. **Data Exploration** (`data-exploration.ipynb`):
   - Download and explore the dataset
   - Clean and filter the data
   - Analyze missing values and distributions

2. **Vector Search** (`vector-search.ipynb`):
   - Create document embeddings using OpenAI
   - Build a Chroma vector database
   - Implement semantic similarity search

3. **Text Classification** (`text-classification.ipynb`):
   - Use zero-shot classification to categorize books
   - Evaluate model performance
   - Apply predictions to unlabeled data

4. **Sentiment Analysis** (`sentiment-analysis.ipynb`):
   - Analyze emotional tone of book descriptions
   - Extract emotion scores for filtering and sorting

## 🔍 How It Works

### 1. Data Preprocessing
- Downloads book metadata from Kaggle
- Cleans descriptions and removes books with insufficient information
- Creates tagged descriptions for vector search

### 2. Vector Search
- Converts book descriptions to numerical embeddings using OpenAI's text-embedding-ada-002
- Stores embeddings in a Chroma vector database
- Finds similar books using cosine similarity

### 3. Text Classification
- Uses Facebook's BART model for zero-shot classification
- Categorizes books into broad categories (Fiction vs Non-fiction)
- Achieves ~78% accuracy on test data

### 4. Sentiment Analysis
- Employs fine-tuned RoBERTa model for emotion classification
- Analyzes sentences individually for better accuracy
- Extracts maximum emotion scores across seven categories

### 5. Recommendation Engine
- Combines semantic similarity with categorical and emotional filtering
- Returns top recommendations with book covers and descriptions

## 🎯 Example Queries

- "A heartwarming story about friendship and growing up"
- "A mystery set in Victorian London"
- "Books about space exploration and the future"
- "A book to teach children about nature"
- "Historical fiction about World War II"

