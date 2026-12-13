<NAME>
======

<Proj description>

Customs
=======

This file is **ONLY** modified by me. (except the index category)
Git structure is **ONLY** modified by me, you are allowed to read, but not to modify.

The general way work will be done in this project is that we will focus on one isolated component at
a time. It is verry important that the structure of the project is kept clean and clear, meaning
that I expect changes to be localized and component glue beeing kept on the small side. I also
expect the agent to ask me for any change to interfaces that would benefit the project, but not to
start adding features by itself.

I expect questions regarding any contradictions, this is verry important, contradictions lead to
a degradation in the project's quality and I can't have that.

I also expect questions regarding features and things that I did not ask for, if you feel that
something is needed and I did not specify it, ask for it.

Only fixes that prove themselves to solve the problem are accepted, if you can't prove that it
resolves the problem then it is not a fix and it shouldn't be added.

Only I add root level files and folders and I expect generaly the structure to be kept.

Structure
=========

"src/" is split into a common directory, holding interfaces between components at that level and
the components themselves. At the root, each component will have it's own makefile, but going deeper
into the source tree, folders will be used to split features. As an imaginary example, src/component1
would look like:

src/
    common/                         -- common to all the components
    component1/
        common/                     -- common inside this particular component
        feature1.h                  -- a feature allways has a header
        feature1/                   -- a feature has a folder named after it
            README.md               -- the folder contains a readme
            priv_feature1.h         -- a private header that is used by the .cpp files
            priv_feature1_aux.h     -- one or more auxiliary headr files (example ...types.h) 
            feature1.cpp            -- one main .cpp file
            feature1_obj1.cpp       -- one or more aditional .cpp files
            feature1_obj2.cpp       -- obj1 and obj2 are examples
        feature2.h
        feature2/
            ...
        makefile                    -- one makefile per component
        run.sh                      -- each compoent (if applicable) is run by this script

docs/                               -- we keep documentation regarding the project in here
data/                               -- data
tests/                              -- testing diverse parts of the project goes in here

Coding
======

1. Max 100 characters wide and 500 lines files.

Index
=====

A glossary of the project. Max 2 lines of description per file

1. AGENTS.md -- this file
2. src/ -- where all the source code lives, one folder per app.
