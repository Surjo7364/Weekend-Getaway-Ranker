# Weekend-Getaway-Ranker

This model takes a 'Source City' as input and recommends the top 3 weekend destinations. 
The ranking will be based on:
- **Distance** 
- **Google review rating**
- **Number of Google reviews (popularity)**

## Features

- Recommends top 3 destinations based on proximity (same zone or state) and quality metrics.
- Uses Google review rating and number of reviews for scoring.
- Easy to use with a simple input prompt.


2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage

1. Open the `visit.ipynb` notebook in Jupyter.
2. Run the cells to load the data and define the function.
3. Enter your source city when prompted.
4. View the top 3 recommended destinations.

## Dataset

The model uses `Top Indian Places to Visit.csv` which contains information about various places in India, including ratings and reviews.

## Future Enhancements

- Implement actual distance calculation using coordinates.
- Add more factors like cost, time of visit, etc.
