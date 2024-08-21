```
using SharperLLM.Util.Dataset;

PromptBuilder pb = new()
{
    System = "dsadasdasd",
    Messages = [
        ("ABC",PromptBuilder.From.user),
        ("DEF",PromptBuilder.From.assistant),
        ("GHI",PromptBuilder.From.user)
    ]
};

var term = ShareGPTDatasetTerm.CreateFromPromptBuilder(pb);
var json = DatasetUtil.SaveShareGPTDataset([term]);

var term2 = DatasetUtil.LoadShareGPTDataset(json);
PromptBuilder pb2 = new();
term2[0].WriteToPromptBuilder(pb2);
```