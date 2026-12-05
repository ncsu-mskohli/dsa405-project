# [dsa405](https://github.com/jon-holt/DSA-405-Student)-project (post-dec5 branch, for continuing this project after completion of the dsa405 course)
This is a project that intends to help compare how used car dealerships price their cars. It compares prices for identical models to see which dealerships charge more for "the same things." It is not very comprehensive, however, at this stage.
<br><br>
**Structure:** [Notebooks](notebooks/) has the code files. [Data](data/) has the data. Each folder has its own `README.md` file/s with descriptors on what's in it and how to navigate it. This `README.md` file is the homepage for the entire project.
<br><br>
**Latest update - 12/5/2026:** The latest stage of our project was developing the [P3 notebook](notebooks/DSA405_002_FA26_P3_mskohli.ipynb). It scrapes three local dealerships in Raleigh, NC, organizes the data for, merges them based on model, and then compares prices on that basis. You can run the notebook from scratch to do all of this without having to upload anything -- just hit "run all". If you don't wish to scrape, you can upload the files from [this folder](data/sample) and instead of hitting "run all", skip the acquisition code sections and go straight to the "Reorganizing the scraped datasets and preparing for merge" section and run code blocks from there onward. 
<br><br>
**Current data sources:** These can be found linked in the [P3 notebook](notebooks/DSA405_002_FA26_P3_mskohli.ipynb). The notebook includes detailed information on the sources and ethics.
<br><br>
**Note:** All [raw data](/data/raw/SOURCES.md) for this project will be uploaded to this repository and never be overwritten, following the "Raw data preserved unmodified" principle. However, the [clean data](/data/clean) and [notebooks](/data/notebooks) are not static! Github saves a copy of them each time they're updated, so you can always go back and find something, but the versions that open up first may not stay consistent as they'll be updated to fit the needs of our project.
<br><br>
**Also note:** At this time, the raw data is irrelevant. The [P3 notebook](notebooks/DSA405_002_FA26_P3_mskohli.ipynb) scrapes, organizes, merges, and performs initial data analysis all at once. We now have [sample data](data/sample). Read more about it above in the 12/5/2026 update.
