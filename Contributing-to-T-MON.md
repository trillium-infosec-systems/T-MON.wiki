A guide to submitting bug reports, best ideas, and new technical challenges.

# Contents

* Submitting an issue
* Open a pull request
   * Edit or Add Challenges
   * Make changes to the repository
   * Claim your free “merchandise”
* Modifying/Making New Challenges
   * Dependencies
   * Directory Structure
   * Input and Output
   * Challenge Description
   * Challenge Names

# Submitting an issue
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


# Open a pull request

Use pull requests to submit changes to the repository for review. All pull requests are reviewed by the project maintainers.

Submitting a basic PR using the Web Interface is easier for beginners and more intuitive, but it is not ideal for making large or complicated changes affecting multiple files within the repository. For more information on how to get started using Git on the command line, we have provided a walkthrough.


# How to Edit or Add Challenges

Any user can edit and add challenges of our framework by following below steps:

1. Pull request us by selecting a specific competency, skill, or technique where you want to update our newly posted new challenge. We'll take a look at it and make a decision based on our findings.
2. Use the T-MON Shell. See the T-MON Shell Help.
3. Write a new test by hand. Use the T-MON Shell as a template.

You can also make changes to existing challenges by editing the desired challenge in a given technique directory. For example, you can make changes to existing Defence Evasion challenge by editing predict/security assessment/OS Pentesting/defense evasion/modified file.


# Make changes to repository


When you're ready to open a pull request, follow these steps:
1.	Navigate to the (Predict, Prevent, Detect and Respond) directory of the t-mon repository.
2.	Select the directory named after the MITRE ATT&CK® technique you want to contribute to. If no such directory exists, create one.
3.	Make changes to the .cpp file in the technique directory.
     * Add cpp file to the directory, if necessary.
     * Create the release file from .cpp file and add generated binary to release folder.
4.	Commit your changes and open a pull request.

# Claim your free “merchandise”

Adhere to these guidelines when modifying/making new challenges.

## Dependencies:

* Provide the source code of any custom binaries.
* If a dependency is built into an operating system by default, don't write any commands to check for or install it.

## Directory Structure:

Each technique or sub technique directory contains the following:

* A .cpp test File
* A Readme File for .cpp file.
* A Readme file for release file.
* A Release File.

## Input and Output

* Use input arguments for items that the user might want to customize.
* Include the technique number in any output file names.

## Challenge Description

* Include a description of what the tech challenge does and a description of the expected output.
* Include links to web pages that describe the attack/challenge in detail, if possible.

## Challenge Name

* Include enough information in the challenge name to give the user a general idea of what the challenge does.


