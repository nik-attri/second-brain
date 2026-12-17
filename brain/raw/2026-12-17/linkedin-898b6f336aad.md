---
author: Zachary Muk
fetched_at: '2026-12-17T09:04:07.792151Z'
id: 898b6f336aad
lane: lead
published: ''
source: linkedin
title: Dysphagia, the medical term for difficulty swallowing, has become personal
  to me lately, especially at weekend dinners.
url: https://www.linkedin.com/posts/zacharymuk_frugalinnovation-designinnovation-sutdepd-activity-7539244724948320256-P1Vq
---

Dysphagia, the medical term for difficulty swallowing, has become personal to me lately, especially at weekend dinners. It affects people in different ways and to varying degrees. For healthcare institutions, that makes it especially important to follow each patient’s care recommendations, including food texture and drink thickness levels defined by the International Dysphagia Diet Standardisation Initiative (IDDSI). But auditing that care can be time-consuming when staff have to fill out paper forms, transcribe the data, and cross-check it against electronic medical records.

So among the many cool products shown at the Innovations in Healthcare Design Exhibition held by Engineering Product Development Pillar [EPD] @ SUTD, we showcased our Dysphagia Audit Tool created at zero additional cost. Perhaps most wouldn't think of redesigned processes as innovations, but that is exactly what the Dysphagia Audit Tool is. 

We digitised and automated the audit using existing Microsoft 365 and Power Platform tools, along with a locally run image recognition model. This kept the workflow familiar and avoided additional app or web hosting costs. Auditors collect data through Microsoft Forms, and Power Automate runs the image recognition model to extract information from bedside headboard photos. We store the data in Excel, use Power Query to clean and format it, and visualise the results in Power BI. We developed the image recognition system in Python using redacted headboard photos, with EasyOCR for text recognition and YOLOX for tile detection.

Throughout the course 01.101 Technologies for Sustainable Global Health, we were taught how impactful frugal innovations are in lower-middle income countries, but how do frugal innovations look like in high-income, developed, advanced Singapore? Community projects like the Dysphagia Audit Tool showed me that there is still so much we can take advantage of operationally using ubiquitous enterprise software from Microsoft before even considering higher-end solutions such as AI for lean operations even in advanced Singapore.

This may not have been my flashiest project to date, but I do think it has been the most impactful. Had an extremely fruitful and fun time this term taking working on this project with Hadi Priyatna Arief Siar Wei Ju Valerie Chua and Adrien Thienpont, under Dr. Julia Yajuan Zhu and NurLuqman Ramlan. Would also like to thank our mentors Yin Yee Wong and Dr Su-yen Tan from Assisi Hospice for their feedback and guidance!

Credits to Hadi and Claude for making the video :)

Singapore University of Technology and Design (SUTD) 
#FrugalInnovation #DesignInnovation #SUTDEPD #SUTDESD #T4SGH
