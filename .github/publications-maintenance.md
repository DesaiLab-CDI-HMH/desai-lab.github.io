# Updating Publications and News

1. Compare the lab’s publication records with the journal or PubMed record. Check for an existing DOI in `_data/publications.yml` before adding an entry.
2. Add the title, ordered list of authors, publication year, and journal to `_data/publications.yml`. Include volume, issue, and pages or article number when available. Use the bare DOI in `doi`, or provide the publisher URL in `url` if a DOI is unavailable.
3. Add lab announcements and selected papers to `_pages/news.md` under the appropriate year. Credit collaborators where applicable. Use lab-led papers when featuring publications on the Research page.
4. Preview the site with `bundle exec jekyll serve`. Check the publication’s year link and follow the citation and news links.

The site reads the YAML directly. `scripts/fetch_publications.py` formats existing records and is optional for manual updates.
