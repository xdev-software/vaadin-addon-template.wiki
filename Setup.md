# Initializing Git
1. Create a new empty GitHub repository with no content
2. Clone this repository locally into a new (temporary) folder
3. Change the origin of the cloned repo so that points to the newly created empty GitHub repo ([this](https://stackoverflow.com/questions/2432764/how-do-i-change-the-uri-url-for-a-remote-git-repository) might be helpful)
4. The newly created GitHub repo should now contain the contents of this template, you can remove the temporary fodler now

# Fill in the template
* Replace ``vaadin-addon-template`` with the repository name
* Replace the placeholder images

# Repository Settings
Some settings may require a public repository

## General
* Disable wikis (they are not used by us because the lack versioning and accessibility)
* Disable discussions (issues are sufficient)
* Enable "Automatically delete head branches" (so that there are no "dead"-PR branches)
* Enable "Limit how many branches and tags can be updated in a single push"

## Collaborators and teams
* Add the ``XDEV Vaadin Addons``-Team with role ``Maintain``

## Branches
* Default branch: ``develop``
* Enable branch protection for
  * ``develop`` (Development-Branch)
  * ``master`` ("Current Release"-Branch)
  * ``gh-pages`` (Online Hosted Documentation)

## Pages
* Source: ``Deploy from a branch``
* Branch: ``gh-pages`` Folder: ``/`` ``(root)``

## Secrets
### Organization Secrets
<i>These need to be added by an organization administrator</i>
* Required for releasing to Maven Central
  * ``MAVEN_CENTRAL_TOKEN``
  * ``MAVEN_CENTRAL_USERNAME``
  * ``MAVEN_GPG_PASSPHRASE``
  * ``MAVEN_GPG_PRIVATE_KEY``
* Required for SonarCloud integration
  * ``SONAR_TOKEN``
* Required for updates from the template
  * ``UPDATE_FROM_TEMPLATE_PAT``

## GitHub apps
* Install SonarCloud (required for SonarCloud integration)
