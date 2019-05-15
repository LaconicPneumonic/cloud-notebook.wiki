<!----- Conversion time: 0.614 seconds.


Using this Markdown file:

1. Cut and paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β17
* Wed May 15 2019 11:39:01 GMT-0700 (PDT)
* Source doc: https://docs.google.com/open?id=17ica0BZ9clAhVg0ZXs_Ny-l0fVaHJC2SIZ02r8CW8Po

WARNING:
You have 3 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 1; ALERTS: 0.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p>
<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Cloud Notebook

_Contact: Anthony Rolland [rolland@alum.mit.edu](mailto:rolland@alum.mit.edu) or [tonyprolland@gmail.com](mailto:tonyprolland@gmail.com) _


# Introduction

Performing ML/AI research can be extremely difficult for the inexperienced scientist. Despite how ubiquitous these tools are to all areas of research, their uses is hidden behind a very steep learning curve. Before one can begin researching, it is necessary to have a working knowledge of programming languages, basic machine learning theory and software/hardware compatibility. Even for the most experienced researchers, hardware upgrades and software changes are both expensive and time draining activities. In order to solve this problem, we proposed “Cloud Notebook”

“Cloud Notebook” is a tool that allows users to perform machine learning research quickly, without much experience and with minimal hardware requirements by offloading compatibility problems, processing and hardware to the cloud. All it requires is the user to sign into their google cloud account in shell and it will launch their own personal instance of a Jupyter server at a static URL.

Presentation:

[https://docs.google.com/presentation/d/1QPiK8dA-wprrlwJIWrxPNe9hN-857aetPubdS73fhLs/edit?usp=sharing](https://docs.google.com/presentation/d/1QPiK8dA-wprrlwJIWrxPNe9hN-857aetPubdS73fhLs/edit?usp=sharing)

_If the link is not active, please see your supervisor for the file._

Throughout the course of this UROP, the following was accomplished:


## Github

[https://github.com/LaconicPneumonic/cloud-notebook](https://github.com/LaconicPneumonic/cloud-notebook)


## User Story

Users will be able to use machine learning tools like tensorflow and jupyter notebooks without owning the hardware or setting up the software by using our product to launch a personalized machine learning read instance in the cloud.


## Features



*   Runs jupyter notebook over https in browser
*   Runs python3, tensorflow and keras
*   Allows users to upload their own training files
*   Launches GPU enabled instance from linux command line
*   Complete setup/installation documentation on Github wiki
*   Frequently asked questions and support enabled through issues


# User Testing

An important part of this project was getting feedback from potential users. During user testing, a lot of faults in the system and overall design were highlighted. The most important takeaways were that a similar product already existed and that the virtual machine had too little disk space. The product that already existed is called “Google Co-Lab”. Upon further investigation, we found that while it is free and a more established product it relies heavily on a time shared GPU. More computationally intensive tasks take a very long time on Co-Lab than they hypothetically would on Cloud Notebook.

You can find the details of the user testing at this link: [https://docs.google.com/spreadsheets/d/1IS59nCklDFIgxQsj_OqysKkznrRN2kUF2vBV3Xp2cFM/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1IS59nCklDFIgxQsj_OqysKkznrRN2kUF2vBV3Xp2cFM/edit?usp=sharing)

_If the link is not active, please see your supervisor for the file._


# Future

From user testing and ideation, we anticipate that the following next steps are paramount:



*   Clustering
    *   In its current implementation, the server crashes when the max disk space is reached. Ideally, we would like the file system size to increase in response to its use. One way of solving this is by creating a cluster of VMs that can adapt to the user’s usage of space.
*   Including more than one GPU to allow faster computation
*   Running on an OS other than Linux (should run in bash terminal on MAC, but is untested)
*   Startup Files
    *   This product is being marketed to users with little background in CS and ML/AI. Including files that not only can provide an example of good ML practice, but can also be ported to new applications would decrease the learning curve for new users

<!-- Docs to Markdown version 1.0β17 -->

