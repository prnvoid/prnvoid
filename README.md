<!-- ====================================================== -->
<!--                    PROFILE HEADER                      -->
<!-- ====================================================== -->

<div align="center">

  <img src="./banner.png" width="100%" alt="Pranav's profile banner"/>

  <br/><br/>

  <h1>Hey, I'm Pranav! 👋</h1>

  <h3>Data Analytics · Data Preprocessing · AI/ML · Information Retrieval</h3>

  <p>
    Integrated M.Tech student in Artificial Intelligence and Machine Learning at VIT Bhopal.
    <br/>
    Interested in turning raw data into meaningful insights and building intelligent, human-centered systems.
  </p>

  <br/>

  <img src="https://komarev.com/ghpvc/?username=prnvoid&label=PROFILE%20VIEWS&color=7C6EE6&style=flat-square" alt="Profile views"/>

</div>

<br/>

<!-- ====================================================== -->
<!--                       ABOUT ME                         -->
<!-- ====================================================== -->

## 01 / About me

```python
class Pranav:
    education = "Integrated M.Tech — AI/ML"
    university = "VIT Bhopal University"
    graduation = 2027

    technical_focus = [
        "Data Analysis & Exploratory Data Analysis",
        "Data Cleaning & Preprocessing",
        "Feature Engineering",
        "Applied Machine Learning",
        "Model Evaluation",
        "Information Retrieval",
        "Generative AI",
        "Human-Centered AI",
    ]

    areas_of_application = [
        "Music Information Retrieval",
        "Recommendation Systems",
        "User Preference Modelling",
        "Long-Tail Music Discovery",
    ]

    currently_developing = [
        "Python & Data Structures",
        "Applied Machine Learning",
        "Generative AI & AI Agents",
    ]
```

- 📊 Work across data exploration, cleaning, preprocessing and transformation to prepare datasets for meaningful analysis and modelling.
- 🔍 Apply data analysis, visualization and feature engineering techniques to identify patterns and derive actionable insights.
- 🧠 Build practical understanding of machine learning workflows, information retrieval and model evaluation.
- 🤖 Explore generative AI, AI agents and human-centered approaches to intelligent systems.
- 🎵 Apply these foundations to computational music intelligence, particularly recommendation systems and personalized music discovery.
- 🎨 Complement technical work with an interest in interface prototyping and thoughtful visual design.
- ⚡ Fun fact: I like treating playlists as behavioural datasets.

<br/>

<!-- ====================================================== -->
<!--                    AREAS OF INTEREST                    -->
<!-- ====================================================== -->

## 02 / Things that keep me curious

<div align="center">

<table>
  <tr>
    <td align="center" width="33%">
      <h2>📊</h2>
      <b>Data & Analytics</b>
      <br/><br/>
      <sub>
        Exploratory Data Analysis<br/>
        Data Cleaning & Preprocessing<br/>
        Feature Engineering<br/>
        Data Visualization
      </sub>
    </td>
    <td align="center" width="33%">
      <h2>🤖</h2>
      <b>AI & Machine Learning</b>
      <br/><br/>
      <sub>
        Predictive Modelling<br/>
        Model Evaluation<br/>
        Information Retrieval<br/>
        Generative AI
      </sub>
    </td>
    <td align="center" width="33%">
      <h2>🎧</h2>
      <b>Music Intelligence</b>
      <br/><br/>
      <sub>
        Music Information Retrieval<br/>
        Recommendation Systems<br/>
        Audio Feature Extraction<br/>
        Long-Tail Discovery
      </sub>
    </td>
  </tr>
</table>

</div>

<br/>

<!-- ====================================================== -->
<!--                    FEATURED PROJECT                     -->
<!-- ====================================================== -->

## 03 / Featured project

### 🎵 Hybrid Music Recommendation System

<a href="https://github.com/prnvoid/hybrid-music-recommendation-system">
  <img src="https://img.shields.io/badge/EXPLORE%20PROJECT-7C6EE6?style=for-the-badge&logo=github&logoColor=white" alt="Explore project"/>
</a>

**Exploring how recommendation systems can connect listeners with music beyond their familiar listening patterns.**

A research-oriented project combining data preprocessing, audio representation learning, similarity search, collaborative filtering and user-controlled exploration.

### Why long-tail music matters

Music can be more than entertainment: it can become part of how people explore identity, express emotions, revisit memories and connect with communities. Niche genres, independent artists and underground scenes also carry distinctive aesthetics, histories and forms of cultural expression that are not always reflected by mainstream popularity.

Recommendation systems influence what listeners encounter. When discovery repeatedly favours already familiar or highly exposed music, relevant work from less-visible scenes can be harder to find. This project explores a different possibility: using musical similarity and preference signals to create pathways between what a listener already enjoys and unfamiliar music they may find meaningful.

The goal is not to recommend obscurity for its own sake, but to make discovery more personal—balancing relevance, familiarity and exploration.

### Inside the project

| Area | Current implementation |
|:--|:--|
| Dataset | Free Music Archive (FMA Small) |
| Working catalogue | 8,000 tracks across 8 top-level genres |
| Audio analysis | MFCC, Chroma CENS, Spectral Contrast, Tonnetz |
| Feature extraction | Librosa 0.11.0 |
| Audio representation | 45-dimensional, family-balanced and L2-normalized vectors |
| Content-based retrieval | Cosine similarity |
| Collaborative filtering | TruncatedSVD; 20 factors selected through inner validation |
| Similarity search | FAISS `IndexFlatIP` exact retrieval |
| Recommendation approach | Percentile rank fusion, metadata-based novelty and unavailable-audio fallback |
| Application | FastAPI with a browser-based Music Discovery interface |

### Some implementation details

- Extracted 45-dimensional audio representations for 7,997 of the 8,000 catalogue tracks.
- Built an exact FAISS index over L2-normalized audio vectors.
- Constructed a synthetic interaction dataset involving 500 users and 14,993 user-track interactions.
- Created a 500 × 6,605 user-item matrix with 99.55% sparsity.
- Selected the 20-factor SVD configuration through an inner-validation procedure, keeping the outer test separate from model selection.
- Implemented audio-profile retrieval, personalized collaborative ranking, relative-popularity exploration and fallback handling for tracks without usable audio.
- Integrated the saved Phase 1/2 artifacts into a local FastAPI application with catalogue, search, recommendation and similar-track routes.

### Evaluation snapshot

| Evaluation | Result |
|:--|--:|
| Audio genre Precision@10 proxy | 30.36% |
| Random expected genre precision | 12.50% |
| Audio genre precision lift over random | 2.43× |
| Held-out audio queries | 1,600 |
| Indexed audio tracks | 7,997 |

<sub>Genre agreement is a broad-label proxy, not ground-truth musical similarity. Collaborative-filtering and hybrid-ranking experiments use simulated interactions and are reported separately in the project README.</sub>

**Research directions:** Music discovery · Long-tail exposure · Cold-start recommendation · User preference modelling · Serendipity · Human-centered evaluation.

<br/>

<!-- ====================================================== -->
<!--                       TECH STACK                        -->
<!-- ====================================================== -->

## 04 / My toolbox

*An evolving collection of technologies and tools I've worked with across data, machine learning, development and creative projects.*

### Programming Languages

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge" alt="SQL"/>
</p>

### Data Analysis, Processing & Visualization

<p>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Seaborn"/>
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Microsoft Excel"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook"/>
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" alt="MATLAB"/>
</p>

### Machine Learning & AI

<p>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Librosa-7C6EE6?style=for-the-badge" alt="Librosa"/>
  <img src="https://img.shields.io/badge/FAISS-1877F2?style=for-the-badge" alt="FAISS"/>
</p>

### Development & Software Tools

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
</p>

### Cloud & Platforms

<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Salesforce-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white" alt="Salesforce"/>
</p>

### Design & Creative Tools

<p>
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Figma"/>
  <img src="https://img.shields.io/badge/Photoshop-31A8FF?style=for-the-badge&logo=adobephotoshop&logoColor=white" alt="Adobe Photoshop"/>
</p>

<br/>

<!-- ====================================================== -->
<!--                  CONCEPTS & INTERESTS                   -->
<!-- ====================================================== -->

## 05 / Concepts & interests

<div align="center">

  <img src="https://img.shields.io/badge/Exploratory%20Data%20Analysis-6C63FF?style=flat-square" alt="EDA"/>
  <img src="https://img.shields.io/badge/Data%20Preprocessing-6C63FF?style=flat-square" alt="Data preprocessing"/>
  <img src="https://img.shields.io/badge/Feature%20Engineering-6C63FF?style=flat-square" alt="Feature engineering"/>
  <img src="https://img.shields.io/badge/Model%20Evaluation-6C63FF?style=flat-square" alt="Model evaluation"/>
  <img src="https://img.shields.io/badge/Information%20Retrieval-7C6EE6?style=flat-square" alt="Information retrieval"/>
  <img src="https://img.shields.io/badge/Recommendation%20Systems-7C6EE6?style=flat-square" alt="Recommendation systems"/>
  <img src="https://img.shields.io/badge/Music%20Information%20Retrieval-7C6EE6?style=flat-square" alt="Music information retrieval"/>
  <img src="https://img.shields.io/badge/Long--Tail%20Discovery-7C6EE6?style=flat-square" alt="Long-tail discovery"/>
  <img src="https://img.shields.io/badge/Generative%20AI-7C6EE6?style=flat-square" alt="Generative AI"/>
  <img src="https://img.shields.io/badge/AI%20Agents-7C6EE6?style=flat-square" alt="AI Agents"/>
  <img src="https://img.shields.io/badge/Human--Centered%20AI-7C6EE6?style=flat-square" alt="Human centered AI"/>
  <img src="https://img.shields.io/badge/Research%20Methodology-555555?style=flat-square" alt="Research methodology"/>
  <img src="https://img.shields.io/badge/Object--Oriented%20Programming-555555?style=flat-square" alt="OOP"/>
  <img src="https://img.shields.io/badge/Prompt%20Engineering-555555?style=flat-square" alt="Prompt engineering"/>

</div>

<br/>

## 06 / Currently in rotation 🎧

*Because there's always something playing in the background.*

| | |
|:---:|:---|
| <a href="https://spotify-github-profile.kittinanx.com/api/view?uid=e75kkznvjoyib1xqg9nl8bs95&redirect=true"><img src="https://spotify-github-profile.kittinanx.com/api/view?uid=e75kkznvjoyib1xqg9nl8bs95&cover_image=true&theme=default&show_offline=false&background_color=3e1437&interchange=false&profanity=false&hide_remaster=false&bar_color_cover=true&bar_color=161d83" width="300" alt="Spotify Now Playing"/></a> | **One track. Another rabbit hole.**<br/><br/>I'm usually drawn in by something small — an unfamiliar instrument texture, an unexpected sample, a production detail or a name buried in the credits.<br/><br/>Then come the liner notes, obscure labels, adjacent releases and three discographies I didn't intend to explore.<br/><br/>**THE LISTENING PROCESS**<br/><br/>A sound → a discovery → a rabbit hole → repeat.<br/><br/><sub>Always listening, ditching stagnancy.</sub> |

<!-- ====================================================== -->
<!--                       CONNECT                           -->
<!-- ====================================================== -->

## 07 / Let's connect

<div align="center">

  <a href="https://github.com/prnvoid">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>

  <a href="https://www.linkedin.com/in/pranav-r-kumar">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>

  <a href="https://www.instagram.com/the.lesser_known/">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
  </a>

  <a href="mailto:pranavrkumar04@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>

</div>
