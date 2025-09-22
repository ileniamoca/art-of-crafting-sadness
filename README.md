# The art of crafting sadness in music

What makes a song "sad"? This is an exploratory analysis of Spotify audio features using BigQuery to investigate how artists compose sad songs and if they follow common assumptions and biases. 

### Objectives
- Are artists composing sad songs using features traditionally associated with sadness?
- Which audio features (valence, tempo, energy, mode, key...) best correlate with "sadness"?

### Tech Stack
- Python (pandas, matplotlib, seaborn)
- Jupyter Notebook
- Google BigQuery (Spotify dataset)
- Google Cloud IAM (service account authentication)

### Assumptions challenged in the EDA
- Sad songs have minor mode.
- Sad songs have slow tempo.
- Sad songs have low energy.
- Sad songs are less danceable.

### Highlights
- The most common mode for low valence songs is actually Major, not minor ☝🏻 
- Songs with higher valence values are more associated to keys with minor mode. 
- Sad songs are not necessarily non-danceable. 
- Songs with low valence do not consistently have low energy!
- Tempo alone is not a clear indicatior of emotional tone. 
  