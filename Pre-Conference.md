
# Pre-Conference

## Setup Subdomain

Start by creating a subdomain that points to your github domain.
In case of BSides Munich this means the following record has to be created for 2021:

```
2021.bsidesmunich.org.	600		CNAME	bsidesmuc.github.io.
```

## Prepare Github Repository

The next step is to create the repository on Github.
This will contain the Jekyll data that is used to build the static website, which will later be served publicly.
This can simply be empty in the beginning. 
Once the initial configuration is finished can the content be pushed and published.


## Prepare the Repository Locally

Copy/Clone the latest repo version.
This can be either **www** or the last year.

Adjust the year to reflect the correct date.
Simply, search and replace worked good enough. 
Some information is stored in the configuartion file `_config.yml`.
Other information is stored directly in the respective pages.

Adjust the information in the navigation bar.
The file `_data/navigation.yml` contains the items for the navbar

Add the information for the recent conference.
The data is stored in `_config.yml` in section `site.conference.archive.a2020`.
This section includes some basic numbers and links to the website and Recordings.
Also, include the information on `index.md` via the following line of code:

```
{% include testimonial_row.html year=site.conference.archive.a2020 %}
```

### Update Dependencies (Optional)

 * [Owl Carousel 2](https://owlcarousel2.github.io/OwlCarousel2/)
