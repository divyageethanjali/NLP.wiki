
#  NLP ICE 1

### Team Members 

 - Ayyappa Ankishetty
 - Divya Geethanjali Birudharaju
 - Jaya Prakash Reddy Gade

## Questions

**1.  Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.**

 - Stop words are a group of words that are commonly used in a language.
 - Stop words are frequently used in Text Mining and Natural Language Processing (NLP) to eliminate words that are so widely used that they contain very little useful information.

Stopwords occur more frequently which will affect the result. So, it is better to remove the stopwords and perform frequency distribution.

**2.   Based on high frequency words what information you can extract from the graph?**
        -  The words that appear the most frequently in written text are known as high frequency words.
        -  High Frequency words in graph defines that text is taking more about the specified word. If "laptop" is the word that has highest frequency, it mean that the text is talking more about laptop.

**3.   Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?**

 - Yes, we can provide different visualization for frequency distribution. Below I have given the example.


![](https://github.com/divyageethanjali/NLP/blob/main/ICE%201%20images/bar%20graph.PNG)

` `import urllib.request`

`from bs4 import BeautifulSoup`

`import nltk`

`from nltk.corpus import stopwords`

`import matplotlib.pyplot as plt`

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`

`html = response.read() `

`soup = BeautifulSoup(html,"html5lib")`

`text = soup.get_text(strip=True)`

`tokens = [t for t in text.split()]  # splitting the words into the list`

`freq1 = nltk.FreqDist(tokens)`

`mylst1 = []`

`for key,val in freq1.items():`
    `if(val < 5 or (key.isdigit())):  # Removing the keys with values less than 5 and Removing the keys which are numerical`
        `mylst1.append(key)`

`for i in mylst1:`
    `if(i in freq1):`
        `del freq1[i]`

`plt.title("Frequency Distribution with stopwords")`

`freq1.plot(10, cumulative = False)  #plotting frequency distribution with stopwords`
`clean_tokens = tokens[:]`

`sr = stopwords.words('english')`

`for token in tokens:`
    `if token in sr:`
        `clean_tokens.remove(token)  #removing stopwords`

`freq2 = nltk.FreqDist(clean_tokens)`

`mylst2 = []`

`for key,val in freq2.items():`
    `if(val < 5 or (key.isdigit())):  # Removing the keys with values less than 5 and Removing the keys which are numerical`
        `mylst2.append(key)`

`for i in mylst2:`
    `if(i in freq2):`
        `del freq2[i]`

`plt.title("Frequency Distribution without stopwords")        `
`freq2.plot(10, cumulative = False)   #plotting frequency distribution with stopwords ``

# Results -

## Frequency Distribution with StopWords

![](https://github.com/divyageethanjali/NLP/blob/main/ICE%201%20images/with%20stopeords.PNG)

## Frequency Distribution without Stopword

![](https://github.com/divyageethanjali/NLP/blob/main/ICE%201%20images/without%20stopwords.PNG)
