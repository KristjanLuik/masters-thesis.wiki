## Cross-Modal Search & Interaction

While multimodal models exist, few handle very diverse data types (e.g., images, text, tabular data). I propose a novel embedding space that is truly generic and works across a broader range of data types beyond typical modalities.

The idea is to create an application that allows users to describe the data they want to index (including different types of data), and then pass it through a pipeline that converts it to a vector database.

Maybe don't even need the user to describe the data and try to guess it, based on structure.

Possibly create another application that can search this database, but if it is just a vector database then could use engines like ElasticSearch or MongoDB. The plus side of making my own is that I could create a pipeline for how I handle user queries.



![Pealkirjata diagramm drawio](https://github.com/user-attachments/assets/7df75045-3c6b-49b1-9724-cb3769c6a586)


### Some good references:
[https://arxiv.org/pdf/1906.12120](https://arxiv.org/pdf/1906.12120)

[How to build Multimodal Retrieval-Augmented Generation (RAG) with Gemini](https://www.youtube.com/watch?v=LF7I6raAIL4) (google already stealing my ideas) 
