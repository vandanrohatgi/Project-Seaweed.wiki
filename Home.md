## Welcome to the Project-Seaweed wiki!

Project Seaweed is a project part of the Google Summer of Code. The Project is being developed under the [OWASP Core RuleSet](https://github.com/coreruleset) team.

## The Idea

Whenever a new CVE is released, security solutions such as firewalls need to test if their product is able to detect the attack or lets it pass through. To gain this information someone needs to make sure if it affects their product, look for proof-of-concept (PoC), read it and execute it against their product. Considering the number of CVEs that are released (thousands) and bypasses that follow after them, doing this by hand is going to use up precious time and resources that could be used elsewhere. The aim of this project is to create an automation program that does all the above work as soon as a PoC is released and sends the results to the desired destination.

## The process

Here is expected flow chart of the whole process:

![image](https://user-images.githubusercontent.com/43648786/170804807-8faeba76-d3ac-40ba-8384-e5500dea8881.png)


## The Tech

We are going to utilize tech such as Python, Docker, Github Actions, Git and a lot more as we figure more and more things out.