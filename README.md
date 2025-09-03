# Streamlit Extract JSON from Review - Modern Version

A modernized version of the Streamlit application for extracting structured data from product reviews using the latest versions of Python 3.13.3, Poetry 2.1.4, Streamlit 1.49+, and LangChain 0.3+ modular architecture.

## Features

- Extract structured information from product reviews
- AI-powered sentiment analysis (Positive, Negative, Neutral, Unknown)
- Delivery time extraction from review text
- Price perception analysis (Expensive, Cheap, Neutral, Unknown)
- Clean bullet-point output format
- Modern dependency stack with minimal packages

## Requirements

- Python 3.13.3 or higher
- Poetry 2.1.4 or higher

## Installation

1. Navigate to the project directory:
```bash
cd 005-streamlit-extract-json-from-review-v1-new
```

2. Install dependencies:
```bash
poetry-2.1.4 install
```

## Usage

1. Start the Streamlit application:
```bash
poetry-2.1.4 run streamlit run main.py
```

2. Open your browser to the displayed URL (typically http://localhost:8501)

3. Enter your OpenAI API key

4. Paste or type a product review in the text area

5. Get structured data extracted in bullet-point format!

## Example Output

For a review like: "This dress is pretty amazing. It arrived in two days, just in time for my wife's anniversary present. It is cheaper than the other dresses out there, but I think it is worth it for the extra features."

The app extracts:
- Sentiment: Positive
- How long took it to deliver? 2 days
- How was the price perceived? Cheap

## Technical Details

### Structured Data Extraction
- **Sentiment Analysis**: Classifies customer satisfaction as Positive/Negative/Neutral/Unknown
- **Delivery Time**: Extracts shipping duration or reports "No information about this"
- **Price Perception**: Determines if customer finds product Expensive/Cheap/Neutral/Unknown
- **Output Format**: Clean bullet-point text for easy reading

### Simple Interface
- **Two-column layout**: Instructions on left, contact info on right
- **Text area input**: Large input field for review text
- **Word limit**: Maximum 700 words per review
- **API key validation**: Secure password input with validation
- **Real-time processing**: Immediate results display

## Migration from Old Version

This version maintains identical functionality to the old version while using modern dependencies. Only **3 lines** of code changed during migration.

## Key Modernizations

- **Python 3.13.3**: Latest Python version with performance improvements
- **Poetry 2.1.4**: Modern dependency management with PEP 621 compliance
- **Minimal LangChain**: Only 2 packages needed for this simple use case:
  - `langchain-core`: PromptTemplate functionality
  - `langchain-openai`: OpenAI integration
- **Streamlit 1.49+**: Latest Streamlit features available

## Code Changes Summary

Only **3 lines** of code changed from the original version:
1. Import: `from langchain import PromptTemplate` → `from langchain_core.prompts import PromptTemplate`
2. Template: `PromptTemplate(input_variables=["review"], template=template)` → `PromptTemplate.from_template(template)`
3. LLM call: `llm(prompt_with_review)` → `llm.invoke(prompt_with_review)`

## Simplest Migration

This is the **simplest migration** of all 5 apps:
- **2 LangChain packages** (minimal dependency footprint)
- **3 lines changed** (clean migration)
- **No complex features** (no file upload, forms, or text splitting)
- **Direct output** (no intermediate processing steps)

## Dependencies

Minimal modern dependency stack:
- `langchain-core>=0.3.0` - PromptTemplate functionality
- `langchain-openai>=0.2.0` - OpenAI model integration
- `streamlit>=1.49.0` - Modern web interface framework

## Data Extraction Categories

The app extracts three key categories:

### 1. Sentiment
- **Positive**: Customer is happy with the product
- **Negative**: Customer is dissatisfied
- **Neutral**: Mixed or balanced opinion
- **Unknown**: Insufficient information to determine

### 2. Delivery Time
- Extracts specific number of days mentioned
- Reports "No information about this" if not found
- Examples: "2 days", "one week", "overnight"

### 3. Price Perception
- **Expensive**: Customer feels product costs too much
- **Cheap**: Customer considers it affordable/good value
- **Neutral**: No strong opinion about price
- **Unknown**: Price not mentioned or unclear
