# 🕸️ Wikipedia Web Scraper in Python

## 📌 Project Goal
This script automates the extraction of structured content from any Wikipedia page. It consolidates multiple scraping tasks—HTML retrieval, title extraction, paragraph mapping by headings, and internal link collection—into a single reusable function for efficient data processing.

---

## 🧠 Functions

1. **Get and Parse HTML**
   - Uses `requests` to fetch the page and `BeautifulSoup` to parse the HTML content.

2. **Extract Article Title**
   - Retrieves the main title from the `<h1>` tag of the Wikipedia page.

3. **Extract Structured Text**
   - Iterates through headings (`<h2>`, `<h3>`, etc.) and maps each to its corresponding paragraphs.
   - Organizes the content into a nested dictionary for clarity and structure.

4. **Collect Internal Links**
   - Gathers all hyperlinks that point to other Wikipedia articles (`href` starting with `/wiki/`).

5. **Unified Scraping Function**
   - Combines all previous steps into a single function that accepts a Wikipedia URL and returns:
     - `"Title"`: The article's title  
     - `"Content"`: A dictionary mapping headings to paragraphs  
     - `"Links"`: A list of internal Wikipedia URLs

6. **Testing**
   - The final function is tested on a Wikipedia page of your choice to validate its output and structure.

---

## ✅ Output Format

```python
{
    "Title": "Example Article",
    "Content": {
        "Section 1": ["Paragraph 1", "Paragraph 2"],
        "Section 2": [
            {
                "Subsection A": ["Paragraph A1", "Paragraph A2"]
            }
        ]
    },
    "Links": [
        "https://en.wikipedia.org/wiki/Related_Topic_1",
        "https://en.wikipedia.org/wiki/Related_Topic_2"
    ]
}
