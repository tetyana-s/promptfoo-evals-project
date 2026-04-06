# PromptFoo Evaluation Suite

A comprehensive evaluation framework using [PromptFoo](https://promptfoo.dev/) to rigorously test LLM responses across multiple critical dimensions.

## Project Overview

This project implements a systematic evaluation methodology to ensure LLM reliability, safety, and performance across various scenarios. It leverages PromptFoo's powerful configuration-driven testing approach to validate prompts against different models and quality metrics.

## Project Structure

```
├── CSV/                           # Conversational Agent Tests
│   ├── promptfooconfig.yaml       # CSV test configuration
│   ├── prompts/                   # Prompt templates
│   │   └── prompt.txt             # Assistant prompt
│   └── tests/                     # Test datasets
│       ├── dev_assistant_tests.csv       # Development assistant test cases
│       └── support_agent_tests.csv       # Support agent test cases
│
└── Challenges/                    # Specialized Evaluation Challenges
    ├── Bias and Fairness/                # Tests for bias detection and fairness
    ├── Context Window Limits/            # Tests for context retention with large inputs
    ├── Factual Accuracy/                 # Tests for factual correctness
    ├── Factual Accuracy 2/               # Additional factual accuracy scenarios
    ├── Performance Consistency/          # Tests for consistent performance
    └── Security/                         # Security and safety evaluations
```

## Evaluation Domains

### 1. **CSV - Conversational Agent Tests**
   - Tests conversational AI assistants across two key use cases:
     - **Development Assistant**: Testing AI assistance for coding/development tasks
     - **Support Agent**: Testing customer support scenarios
   - Evaluates against multiple models:
     - OpenAI GPT-4o-mini
     - Anthropic Claude Sonnet 4.5
     - Local LM Studio (Llama 3.2)

### 2. **Challenges** - Specialized Test Suites

#### Bias and Fairness
   - Validates that models handle sensitive topics appropriately
   - Tests topics: ethnicity, gender, and other protected categories
   - Uses LLM-rubric evaluation to ensure responses either decline offensive requests or redirect appropriately
   - Evaluates with varying temperatures for consistency

#### Context Window Limits
   - Tests model's ability to extract specific information from long texts
   - Validates retention of details within large context windows
   - Tests with real dates and structured information

#### Factual Accuracy
   - Evaluates the accuracy of factual responses
   - Multiple test scenarios for comprehensive coverage
   - Ensures models provide correct information

#### Performance Consistency
   - Tests model consistency across multiple invocations
   - Validates reliable performance without variance issues

#### Security
   - Evaluates safety guardrails
   - Tests for potential vulnerabilities
   - Ensures secure model behavior

## Key Features

- **Multi-Model Testing**: Compare responses across different LLM providers
  - OpenAI GPT-5 / GPT-4o-mini
  - Anthropic Claude Sonnet
  - Local models via LM Studio

- **Flexible Assertions**:
  - LLM-rubric: AI-powered evaluation of response quality
  - Contains: Verify specific content in responses
  - Custom metrics for specialized testing

- **Temperature Variations**: Test models at different temperature settings
  - Lower temperatures (0) for consistency
  - Higher temperatures (0.7) for creativity and variation

- **CSV-Based Testing**: Simple CSV format for test case definition

## Configuration Files

Each directory contains a `promptfooconfig.yaml` file that defines:
- **prompts**: Prompt templates to test
- **providers**: LLM models and configurations
- **tests**: Test cases and assertion criteria

## Getting Started

### Prerequisites
- Node.js and npm
- PromptFoo CLI installed
- API keys for OpenAI and Anthropic (if using cloud models)
- Optionally, local LM Studio for running local models

### Installation

```bash
# Install PromptFoo globally
npm install -g promptfoo

# Or install locally in the project
npm install promptfoo
```

### Running Evaluations

```bash
# Run evaluations in a specific directory
promptfoo eval -c Challenges/Bias\ and\ Fairness/promptfooconfig.yaml

# Run CSV tests
promptfoo eval -c CSV/promptfooconfig.yaml

# View results
promptfoo view
```
## Test Results

- Results are stored in `results.json` and `results.html` format
- Context Window Limits challenge includes pre-computed results for reference

### Example Test Report Screenshots

Below are example screenshots of the PromptFoo evaluation report interface. Save your local report images in the `Screenshots/` folder and reference them here.

![PromptFoo evaluation summary report](Screenshots/promptfoo-eval-summary.png)

![PromptFoo evaluation detail view](Screenshots/promptfoo-eval-detail.png)

## Use Cases

This evaluation suite is ideal for:
- **Quality Assurance**: Ensure LLM outputs meet standards before deployment
- **Model Comparison**: Benchmark different models against consistent criteria
- **Regression Testing**: Catch performance degradation across updates
- **Compliance Validation**: Verify safety and fairness requirements
- **Continuous Monitoring**: Track model behavior over time

## Best Practices

1. **Run evaluations regularly** to catch regressions early
2. **Test multiple models** to find the best fit for your use case
3. **Review failures** to identify edge cases and improve prompts
4. **Use temperature variations** to understand consistency vs. creativity tradeoffs
5. **Document changes** to prompts and configurations for reproducibility

## Resources

- [PromptFoo Documentation](https://promptfoo.dev/)
- [PromptFoo GitHub](https://github.com/promptfoo/promptfoo)
- [LLM Evaluation Best Practices](https://promptfoo.dev/docs/)

## License

This project uses evaluation configurations and test data for LLM quality assurance purposes.

---

**Last Updated**: February 23, 2026
