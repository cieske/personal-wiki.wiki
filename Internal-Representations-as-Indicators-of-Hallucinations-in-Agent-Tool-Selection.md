## Existing method to evaluate hallucination
- Using benchmark dataset
- Need multiple forward pass in a simulated environment

## Proposed method
- Use internal representation to find hallucination
  - Can run in production-level w/ low latency

### Assumption
- Tool-calling information mightbe encoded within the transformer representation
  - Especially in the final transformer layer

### Type of hallucinations
- Function selection error
  - Use an undefined tool
- Function appropriateness error
  - Use a tool that is not fitted to the given context, even if it exists
- Parameter error
  - Use an inappropriate tool parameter
- Completeness error
  - Missing required parameter
- Tool bypass error
  - Generate response w/o tool

### Extract information from the final transformer layer
- Concat. of the below representations:
  - Initial sub-token of the predicted function name
  - Mean pooling of all tokens spanning the argument region
  - The closing delimiter token, ), }, etc.

### Construct training dataset of classifier
- Original dataset: Glaive Function-Calling
  - Contains (query, contextual information, tool, argument)
- Inference w/o tool, argument
- Parsing tool, argument from LLM's response, compare to the ground-truth
- Collect representation from the final transformer layer & label
- Train 2-layer MLP for classifier