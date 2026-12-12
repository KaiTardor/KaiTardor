<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=26&amp;duration=3200&amp;pause=1200&amp;color=3B82F6&amp;center=true&amp;vCenter=true&amp;width=500&amp;lines=Kai+Tardor;Data+Engineering+%26+Applied+ML" alt="Kai Tardor · Data Engineering & Applied ML" />

**Computer Engineering M.Sc. student · University of Granada**

I build data pipelines and work on computer vision. My latest projects turn Clash of Clans war logs into analytics and test how well deepfake detectors generalize to unfamiliar data.

[![Try ClanReport](https://img.shields.io/badge/Try_ClanReport-1D4ED8?style=for-the-badge&logo=streamlit&logoColor=white)](https://clanreport.onrender.com/)
[![Explore BeSharp](https://img.shields.io/badge/Explore_BeSharp-6D28D9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/KaiTardor/TFM_app)

</div>

---

## Featured projects

| Project | What I built | Explore |
| --- | --- | --- |
| ⚔️ **ClanReport** | An end-to-end data project for analyzing Clash of Clans war history. It ingests war data from the game API, updates a medallion pipeline incrementally, and serves rankings and historical stats through a Streamlit app. I built the original pipeline on Snowflake and migrated it to Databricks. | [Demo](https://clanreport.onrender.com/) · [Ingestion](https://github.com/KaiTardor/COC_ingesta) · [Data models](https://github.com/KaiTardor/COC_Medallion) · [App](https://github.com/KaiTardor/COC_App) |
| 🔍 **BeSharp · Deepfake Detection** | My master's thesis investigates how well detectors trained on facial deepfakes transfer to unseen manipulation techniques and other image domains. BeSharp is the companion mobile app for trying image detection. | [Mobile app](https://github.com/KaiTardor/TFM_app) |
| 🧪 **Dataset Distillation** | For my bachelor's thesis, I evaluated how dataset distillation, quantization, and sample selection affect training set size and image classification accuracy on MNIST, Fashion-MNIST, and CIFAR-10. | [Code and experiments](https://github.com/KaiTardor/Data_Destilation) |

<details>
<summary>How ClanReport turns war logs into analytics</summary>

1. **Collect.** Python and GitHub Actions fetch war data and prepare batches from the Clash of Clans API. [Ingestion code](https://github.com/KaiTardor/COC_ingesta)
2. **Model.** Databricks and dbt build incremental war and attack models, with tests for keys, relationships, and consistency across war records. [Data models and tests](https://github.com/KaiTardor/COC_Medallion)
3. **Serve.** Databricks publishes Parquet snapshots. Streamlit and DuckDB use those snapshots to display clan and player rankings and historical stats. [App code](https://github.com/KaiTardor/COC_App)

</details>

## Tools I work with

### Data engineering and analytics

- **Pipelines and modeling** · Python, SQL, PySpark, dbt, Snowflake, Databricks, Delta Lake and Unity Catalog
- **Orchestration and CI** · GitHub Actions and n8n
- **Serving and dashboards** · Parquet, DuckDB, Streamlit and Power BI

### Master's thesis · Deepfake detection

- **Training and evaluation** · PyTorch and CUDA for GPU experiments, NumPy and scikit-learn for feature-based classifiers and evaluation, and Bash and Conda on Linux for running experiments.
- **Visual encoders** · CLIP ViT-L/14, SigLIP ViT-B/16 and MobileCLIP2-S2, using OpenCLIP, Hugging Face Transformers and timm.
- **Model adaptation** · Frozen encoders with logistic regression or k-nearest neighbors, fine-tuning, test-time adaptation and one-class anomaly detection.
- **Benchmarks and generalization** · DF40 and DeepfakeBench for facial deepfakes, plus external datasets such as CIFAKE and GenImage. I compare transfer across manipulation methods and image domains using ROC AUC, average precision and equal error rate.

### BeSharp · Android app

- **Interface and navigation** · Kotlin, Jetpack Compose, Material 3, Navigation Compose and Coil.
- **State, storage and background processing** · ViewModel and StateFlow for screen state, Room for analysis history and WorkManager for background checks.
- **Image analysis and provenance** · OkHttp and Gson for inference and provenance APIs, AndroidX ExifInterface for image metadata, and OpenAI Content Provenance for C2PA and SynthID checks on supported images.
- **Build and testing** · Android SDK, Gradle, JUnit, Compose UI Test and MockWebServer.

---

## GitHub activity

<p align="center">
  <a href="https://github.com/KaiTardor#js-contribution-activity">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=KaiTardor&amp;theme=github-dark-blue&amp;hide_border=true" />
      <img src="https://streak-stats.demolab.com/?user=KaiTardor&amp;theme=default&amp;hide_border=true" alt="KaiTardor's GitHub contribution totals and streaks" />
    </picture>
  </a>
</p>

[See contribution activity on GitHub](https://github.com/KaiTardor#js-contribution-activity)
