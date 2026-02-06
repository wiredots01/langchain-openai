# LangChain Chat Application

A collection of Jupyter notebooks exploring LangChain features including Model I/O, LCEL (LangChain Expression Language), chat templates, and more.

## Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd chatapp
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the root directory with your API keys:

```
OPENAI_API_KEY=your_openai_api_key_here
LANGCHAIN_API_KEY=your_langchain_api_key_here
```

**Important:** Never commit your `.env` file to version control!

### 5. Start Jupyter

```bash
jupyter notebook
# or
jupyter lab
```

## Project Structure

The project contains various notebooks exploring different LangChain concepts:

- `chat-openai.ipynb` - OpenAI chat integration
- `chat-templates.ipynb` - Working with prompt templates
- `output-parser.ipynb` - Parsing LLM outputs
- `piping-lcel.ipynb` - LangChain Expression Language
- `runnable-parallel.ipynb` - Parallel execution
- `streaming-invoke.ipynb` - Streaming responses
- `few-shot.ipynb` - Few-shot learning examples
- And more...

## Dependencies

Main packages used:
- `langchain` - LangChain framework
- `langchain-openai` - OpenAI integration
- `langgraph` - Graph-based workflows
- `openai` - OpenAI API client
- `python-dotenv` - Environment variable management
- `jupyter` / `jupyterlab` - Interactive notebooks

See `requirements.txt` for the complete list.

## Jupyter Notebook Best Practices

### Automatic Output Clearing

This project includes a pre-commit hook that automatically clears notebook outputs before committing. This ensures:
- No sensitive data is accidentally committed
- Smaller repository size
- Cleaner git diffs (only code changes, not output changes)

The hook is automatically installed in `.git/hooks/pre-commit`.

### Manual Output Clearing

To manually clear all notebook outputs:

```bash
python3 clear_notebooks.py
```

Or clear specific notebooks:

```bash
python3 clear_notebooks.py notebook1.ipynb notebook2.ipynb
```

## License

[Add your license here]
