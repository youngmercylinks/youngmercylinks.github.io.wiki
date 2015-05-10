# Head include
The head include file specifies the following Open Graph attributes:
* og:url
* og:site_name
* og:image
* og:image:width
* og:image:height
* og:locale
* og:title
* og:description

# config.yml
The `config.yml` file specifies a number of default Open Graph attributes, using the following YAML markup:

    og:
      image:
         location: "/OpenGraph_2015-05-05.png"
         width: 1200
         height: 650

Any of these variables can be overridden in the YAML front matter of an individual page or post.