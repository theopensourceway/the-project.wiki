## Logo design history and inspirations

The historical look and feel for the project is visible here:

* https://www.theopensourceway.org/
* https://www.theopensourceway.org/book/ (Red Hat downstream version)
* https://www.theopensourceway.org/wiki/Main_Page (_the logo and dandelion background theme were contributed by the Red Hat Brand team who worked on the opensource.com design_)
  * Wiki header with text logo and dandelion theme:  ![Header image that is broadly an up close image several dandelion seeds, with the words "The Open Source Way" stacked in four lines as a type logo on the flush-left side of the image.](https://github.com/theopensourceway/theopensourceway_old_website/blob/master/website/media/images/tosw_wikimedia_header_1941x220.svg)
  * Barnraising aesthetic:  ![Stylized image of a group of people apparently involved in a 19th century barn raising, with the walls all raised, and several dozen of people dressed in 19th century clothing. Image ic CC BY SA 3.0 licensed.](https://www.theopensourceway.org/w/images/d/d3/Barnraising_TOSW.jpg)
  * [Discussion of logos during 2020 rebranding](https://github.com/theopensourceway/the-project/issues/13)

Some related, even 'sibling', projects' logos:

* [OSPRI](https://ospri.ssri.duke.edu/):  ![Image of OSPRI project logo of a stylized osprey bird, the letters 'OSPRI', and the sub-title, "Open Source Pedagogy, Research + Innovation"](https://ospri.ssri.duke.edu/sites/ospri.ssri.duke.edu/files/logo_ospri_250-compressor.png)
* [opensource.com](https://opensource.com):  ![Logo for opensource.com in the form of the words "open source .com" on stacked on three separate lines, in a lowercase sans-serif font.](https://opensource.com/sites/all/themes/opensource/images/footer_logo.svg)
* [Teaching Open Source](http://teachingopensource.org) ([logo source](https://github.com/OSAS/posse-tos-logos/tree/master/TOS)):  ![Green leaf logo with letters "TOS" underneath in the same font as the POSSE and OSPRI logos.](http://teachingopensource.org/wp-content/uploads/2017/03/TOS_logo_120px_leafinitials-1.png)
  * [TOS POSSE](http://teachingopensource.org/posse/) ([logo source](https://github.com/OSAS/posse-tos-logos/tree/master/POSSE)):  ![Logo with the same font as TOS and OSPRI logos, with the capitalized word POSSE on top having the "O" replaced by an owl icon, and the words "Professors' Open Source Software Experience" underneath.](https://github.com/OSAS/posse-tos-logos/blob/master/POSSE/1_primary/POSSE_logo_primary_RGB.png)

## Previous build processes
Former versions of the Open Source Way Guidebook were published via scripted build process. These were the semi-automated steps for building the book from source into HTML and PDF, then publishing it on theopensourceway.org:

1. Clone the `guidebook` and `theopensourceway_old_website` repos to your local system, side by side in the same directory
   * The build/publish scripts expect the repos to be in the same directory.
2. In the terminal `cd` into the directory where you have the clone of the `guidebook` repo.
3. Make any changes to content in the Asciidoc source, then commit them and push the changes to GitHub.
4. To build the book for testing your changes, from the command line inside of the `guidebook` directory, run this command:

    > ./build-book.sh

5. When the script is complete, there will be new PDF and HTML files in the same directory.
6. To publish the book, run this command, which starts by rebuilding the book, copying it to the website repo, and then committing and pushing to GitHub.
    > ./publish-book.sh
7. Once the script has run, the automation will update theopensourceway.org within a few minutes typically.

If you do not have an sshkey enabled with GitHub, the script will pause and wait for your password entry for the `git push` step.