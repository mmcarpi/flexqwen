# FlexQwen

Source code for the paper: *FlexQwen: Exploring Hybrid Objectives and Text Originality for Portuguese*

Paper available at [PROPOR 2026 Proceedings](https://aclanthology.org/2026.propor-1.114/).

Models and datasets available at [Hugging Face](https://huggingface.co/collections/mmcarpi/flexqwen).


## Citation
```
@inproceedings{carpi-finger-2026-flexqwen,
    title = "{F}lex{Q}wen: Exploring Hybrid Objectives and Text Originality for {P}ortuguese",
    author = "Carpi, Miguel de Mello  and
      Finger, Marcelo",
    editor = "Souza, Marlo  and
      de-Dios-Flores, Iria  and
      Santos, Diana  and
      Freitas, Larissa  and
      Souza, Jackson Wilke da Cruz  and
      Ribeiro, Eug{\'e}nio",
    booktitle = "Proceedings of the 17th International Conference on Computational Processing of {P}ortuguese ({PROPOR} 2026) - Vol. 1",
    month = apr,
    year = "2026",
    address = "Salvador, Brazil",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.propor-1.114/",
    pages = "1079--1084",
    ISBN = "979-8-89176-387-6",
    abstract = "While scaling laws suggest increasing model and dataset sizes for better results, efficient pre-training techniques for low-resource scenarios present unique challenges that require further investigation. This work introduces FlexQwen, a model based on the Qwen 3 architecture adapted for a hybrid causal-masked objective, and the Carolina Originality dataset, a subset of the Corpus Carolina tailored for efficient pre-training in Portuguese. We investigate two primary research questions: the influence of hybrid masked-causal modelling and the impact of text originality on model performance. Our experiments compare a high-originality \textit{Gold} split against a length-matched control group. Results indicate that hybrid objectives may be viable for efficient training. Furthermore, we provide open access to our code, datasets, and training logs to foster further research in efficient Portuguese LLMs."
}
``` 
