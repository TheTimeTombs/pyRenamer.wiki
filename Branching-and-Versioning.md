This page discusses the policies used in this repo to version the software and create branches.

# Versioning

Many software projects use the semantic versioning system to name important releases of software. This system uses the numbering system where updates are written in the form MAJOR.MINOR.PATCH. Each update is determined to be in the category of a major update, a minor update, or a patch. These are then assigned numbers based on when they are released and added to the version number to produce something

## Date of Release Versioning System

In my opinion, using the ISO date as the release number is a better alternative for versionining. This system uses the ISO date (e.g. 20220101 for January 1, 2022) to show version numbers. Here are reasons why I prefer this versionining system:

1. A quick look at the version number quickly shows when the software was last updated. This is useful because:    
    * A recent date could indicate that the software is still actively maintained. A version such as 20211112 would indicate that the project was updated recently whereas a version number such as 2.5.3 does not provide this information.
    * Software changes very rapidly with updates to underlying libraries and systems (e.g. updates to Gtk+ and Python libraries). Using a date for the version number would hopefully give a better indication as to whether the software has been updated to work with modern libraries and systems.
2. The version numbers don't require determining if the release is a major or minor release. Many software projects differ on when they have reached version 1.0 or how often they change the major version number. A look at how browsers have changed their versioning over the years shows how this can happen. Using the date as a version number is less subjective and I have always been a fan of removing subjectivity when possible.
3. With git, unstable changes can be maintained in a separate branch, and only merged when they are stable. This would remove the need to have a versioning system that identifies stable and unstable releases. Developers and testers could simply pull from the development branch if they wanted to try new features.

