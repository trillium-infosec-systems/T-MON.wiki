A guide to submitting bug reports, best ideas, and new technical challenges.

## [Contents](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#contents)

* [Submitting an issue](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#submitting-an-issue)
* [Open a pull request](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#open-a-pull-request)
   * [How to edit or add challenge](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#how-to-edit-or-add-challenge)
   * [Make changes to the repository](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#make-changes-to-the-repository)
   * [Claim your free "Merchandise"](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#claim-your-free-merchandise)
* [Modifying/Making new challenges](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#modifyingmaking-new-challenges)
   * [Dependencies](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#dependencies)
   * [Directory Structure](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#directory-structure)
   * [Input and Output](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#input-and-output)
   * [Challenge description](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#challenge-description)
   * [Challenge name](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#challenge-name)

## [Submitting an issue](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#submitting-an-issue)
We use GitHub issues to track the following:

* Bug reports, including broken challenges
* New Idea
* Requests for updates or changes

View the list of current issues [Issues](https://github.com/trillium-infosec-systems/T-MON/issues). If you have a new issue, [Submit Issues](https://github.com/trillium-infosec-systems/T-MON/issues)

    * Issues Here > GitHub issues
    * Submit it here
         * Idea
         * Submitting a new request
         * Problem
         * Website Change

![submitting an issue](https://user-images.githubusercontent.com/78997096/140516797-118bd0e8-64b4-4c9e-b09d-5f459f7f0b22.png)


## [Open a pull request](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#open-a-pull-request)

Use pull requests to submit changes to the repository for review. All pull requests are reviewed by the project maintainers.

Submitting a basic PR using the Web Interface is easier for beginners and more intuitive, but it is not ideal for making large or complicated changes affecting multiple files within the repository. For more information on how to get started using Git on the command line, we have provided a [Walkthrough](https://github.com/trillium-infosec-systems/T-MON/wiki/Git-Command-Line).


### [How to edit or add challenge](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#how-to-edit-or-add-challenge)

Any user can edit and add challenges to our framework by following below steps:

1. Pull request us by selecting a specific competency, skill, or technique where you want to update our newly posted new challenge. We'll take a look at it and make a decision based on our findings.
2. Use the T-MON Shell. See the T-MON Shell Help.
3. Write a new test by hand. Use the T-MON Shell as a template.

You can also make changes to existing challenges by editing the desired challenge in a given technique directory. For example, you can make changes to the existing Defence Evasion challenge by editing predict/security assessment/OS Pentesting/defense evasion/modified file.


### [Make changes to the repository](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#make-changes-to-the-repository)


When you're ready to open a pull request, follow these steps:
1.	Navigate to the (Predict, Prevent, Detect and Respond) directory of the t-mon repository.
2.	Select the directory named after the MITRE ATT&CK® technique you want to contribute to. If no such directory exists, create one.
3.	Make changes to the .cpp file in the technique directory.
     * Add .cpp file to the directory, if necessary.
     * Create the release file from the .cpp file and add generated binary to the release folder.
4.	Commit your changes and open a pull request.

### [Claim your free "Merchandise"](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#claim-your-free-merchandise)

First-time contributors receive a free T-MON “t-shirt or any merchandise” when their pull request is merged. Email Akash Pervaiz at akash.pervaiz@infosecurity.com.pk to receive your prize.

## [Modifying/Making new challenges](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#modifyingmaking-new-challenges)

Adhere to these guidelines when modifying/making new challenges.

### [Dependencies](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#dependencies)

* Provide the source code of any custom binaries.
* If a dependency is built into an operating system by default, don't write any commands to check for or install it.

### [Directory Structure](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#directory-structure)

Each technique or sub technique directory contains the following:

* A .cpp test File
* A Readme File for .cpp file.
* A Readme file for release file.
* A Release File.

### [Input and Output](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#input-and-output)

* Use input arguments for items that the user might want to customize.
* Include the technique number in any output file names.

### [Challenge description](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#challenge-description)

* Include a description of what the tech challenge does and a description of the expected output.
* Include links to web pages that describe the attack/challenge in detail, if possible.

### [Challenge name](https://github.com/trillium-infosec-systems/T-MON/wiki/Contributing-to-T-MON/_edit#challenge-name)

* Include enough information in the challenge name to give the user a general idea of what the challenge does.


