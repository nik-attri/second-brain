---
author: Ikram Kenida
fetched_at: '2026-12-22T09:41:55.223489Z'
id: c289b327ef52
lane: lead
published: ''
source: linkedin
title: '📸 Imagine a customer sends your chatbot a photo and says:

  "3andkom hada?" (Do you have this one?)

  No product name. No re'
url: https://www.linkedin.com/posts/ikram-kenida-391729224_ai-computervision-machinelearning-activity-7541072678217121792-BWCW
---

📸 Imagine a customer sends your chatbot a photo and says:
"3andkom hada?" (Do you have this one?)
No product name. No reference. Just a picture.
Now what? Does the chatbot guess? Ask the customer to describe it? Search manually through hundreds of products?
We wanted RapidoAI to do something smarter.
For our Master's thesis project, we built a visual product search system that can understand what a customer is showing, not just what they're typing.
Here's what happens behind the scenes:
🔹 First, we use SigLIP to turn every product image in the seller's catalog into a numerical representation called an embedding.
🔹 We store those embeddings in advance.
🔹 When a customer sends a photo, we encode it using the same model.
🔹 Then FAISS searches for the 5 closest matches in the catalog.
🔹 Finally, we check product availability before giving the customer an answer.
But choosing the model was another interesting part of the work.
Why SigLIP instead of CLIP?
Both models connect images and text, but there's an interesting difference in how they learn:
CLIP uses a contrastive objective with softmax: matching pairs compete against other pairs in a batch.
SigLIP uses a sigmoid-based objective: it evaluates image-text pairs independently.
The SigLIP paper reported improvements over comparable CLIP-style training, which made it an interesting choice for our project.
And there's another reason I liked this approach:
Imagine a seller adds 50 new products tomorrow.
With retrieval, we don't need to retrain a product classifier. We just generate embeddings for the new products and add them to the index.
Of course, there's a catch.
A visually similar product isn't necessarily the exact same product. That's why testing with real customer photos, different angles, lighting and backgrounds matters so much.
This project taught me something important:
Sometimes, the interesting part of AI isn't making a model generate an answer. It's figuring out how to connect the model to a real problem and build a system that actually solves it.
💬 If you were building this feature, would you start with CLIP or SigLIP? And why?
#AI #ComputerVision #MachineLearning #ImageProcessing #DeepLearning
