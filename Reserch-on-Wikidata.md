# **What’s Wikidata?**
 
Imagine a massive, super-organized library where every fact about anything is stored in a way computers can read. That’s **Wikidata**. It’s the structured, “machine-readable” cousin of Wikipedia.
 
Everything in Wikidata is an **entity** with a unique ID. Facts about entities are stored as **statements**, and each statement uses a **property** to describe the relationship.
  

For example, take **The Mona Lisa**:

- **Entity**: The Mona Lisa → Q12418
    
- **Properties**:
    
    - **instance of (P31)** → painting
        
    - **creator (P170)** → Leonardo da Vinci
        
    - **location (P276)** → Louvre Museum
        
    

  Or Berlin:

- **Entity**: Berlin → Q64
    
- **Properties**:
    
    - **instance of (P31)** → city
        
    - **country (P17)** → Germany
        
      
This system makes it easy to ask questions like:

- “Which paintings did Leonardo da Vinci create?”
    
- “Which cities are in Germany?”
      

Wikidata **knows exactly which entity you mean**, so you don’t have to worry about ambiguous names.

---

## **Why Wikidata is Useful**

- **Everything’s linked**: People, places, paintings, events—they’re all connected.
- 
- **Centralized and consistent**: One source of truth across Wikipedia, Wikimedia Commons, and other projects.
    
- **Open and free**: Perfect for research, apps, or experiments.
    
- **Multilingual**: Same data, many languages.

---

## **Testing the Wikidata Query Service**

Wikidata isn’t just a database—you can **ask it questions** using SPARQL. Think SQL, but for knowledge graphs.
### **Example Query: Leonardo da Vinci Paintings**

Let’s find some paintings by Leonardo da Vinci:

```
SELECT ?painting ?paintingLabel WHERE {
  ?painting wdt:P31 wd:Q3305213;   # painting
            wdt:P170 wd:Q762;      # creator = Leonardo da Vinci
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
LIMIT 10
```

Breaking it down:

- ?painting wdt:P31 wd:Q3305213 → “Give me all things that are paintings.”
    
- wdt:P170 wd:Q762 → “Where the creator is Leonardo da Vinci.”
    
- SERVICE wikibase:label → “Also, give me readable names in English.”
    
- LIMIT 10 → “Just give 10 results.”
    
Run it in the [Wikidata Query Service](https://query.wikidata.org/) and you get a neat list of Leonardo’s paintings, including **The Mona Lisa**.

---

## **Quick Glossary**

|**Term**|**What it Means**|
|---|---|
|**Entity**|A thing in Wikidata (like The Mona Lisa, Berlin, Leonardo da Vinci)|
|**Property**|A trait or relationship (creator, location, instance of)|
|**Statement**|A fact about an entity|
|**SPARQL**|The query language you use to ask questions|
|**WDQS**|Wikidata Query Service, where you run SPARQL queries|

---

## **Why This Matters**

  
Imagine doing research:

- “Which museums have paintings by Leonardo da Vinci?”
    
- “Which cities in Germany have more than 1 million people?”
    
- “List all paintings in the Louvre.”
    

Instead of scraping pages manually or relying on Generative AI, **Wikidata + SPARQL** gives answers in seconds. 