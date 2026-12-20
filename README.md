# Why Do Customers Give 1 Star? Review Text Analysis (Python)

![Why customers give 1 star](themes.png)

## Question
What do unhappy customers write in their reviews, and what does it tell the company to fix first?

## Data
Olist Brazilian E-Commerce Public Dataset (Kaggle), reviews table: 99,224 reviews. Only 41.3% include a written comment. There are 11,424 one-star reviews, and 8,745 of them include a comment. Comments are written in Portuguese.

## Method
- Loaded the reviews with pandas and checked missing values and score counts.
- Filtered to 1-star reviews that have a comment.
- Cleaned the text (lowercase, split into words, removed common filler words) and counted the most frequent words.
- Grouped comments into four themes using keyword patterns (regular expressions), then charted each theme's share with matplotlib.

## Findings
- The most common words in 1-star comments are "não" (not), "produto" (product), "recebi" (I received), "comprei" (I bought) and several delivery words such as "entrega", "entregue", "chegou" and "prazo".
- Share of 1-star comments mentioning each theme:
  - **Not received: 28.0%** (2,451 comments)
  - Late or past the deadline: 10.1% (887)
  - Wrong or different product: 7.1% (618)
  - Defective or broken: 4.3% (376)
- Customers complain far more about orders that never arrived than about orders that arrived late. This fits a finding from the companion Power BI project: orders with no delivery date have an average review score of 1.76, even lower than late orders (2.27).

## Recommendations
1. **Watch orders that pass their promised date without arriving.** Contact those customers early with an update or a refund option, before they leave a review.
2. **Find where non-delivery comes from.** Join review data with seller and region data to see which sellers or areas have the most "not received" complaints, and fix those first.
3. **Report undelivered and late orders separately.** They are different problems with different causes, and the first is the bigger complaint.

## Limitations
- Themes are based on keywords chosen by the analyst. A comment can match more than one theme, and more than half of the 1-star comments match none of the four, so other complaints exist.
- Only about 4 in 10 customers write a comment, and those who do may feel more strongly than those who do not.
- Some "not received" comments may come from customers who reviewed before an order finally arrived. This was not checked.
- Customers sometimes type without accents (for example "nao" and "não"). These were counted as separate words in the word count.

## Files
- `olist_review_text_analysis.ipynb`: the Python notebook
- `themes.png`: chart of complaint themes
