# ML_Code_Generation

## Usage

1. Set your OpenAI API key as an environment variable:
```bash
export OPENAI_API_KEY="your_api_key_here"   # macOS / Linux
setx OPENAI_API_KEY "your_api_key_here"     # Windows
```

2. Generate the example JSON:
```bash
python create_json.py
```

3. Run code generation:
```bash
python code_gen.py
```

## Output

- `pim_arch_examples.json` — example input  
- `api_output.json` — generated output  
- `api_output_with_verification.json` — generated output with verification results