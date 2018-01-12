> This is an archived copy of the software development plan Gaurav wrote up in December 2017. The plan itself is now being maintained as [a Github project](https://github.com/phyloref/organization/projects/1), and the overall list of [[project aims and goals]] has been moved to this Wiki, and should be edited there.

This software development plan is intended as to list all the software components we would like to build as part of the Phyloreferencing project. It will provide us with a comprehensive overview of current and future development efforts, organize development into phases, and allow us to precisely scope each component. Given that this is a research project, these plans (and especially the time estimates) should be generally considered extremely approximate and may change dramatically based at what we learn at each stage of development.

# Software components
> These have been entirely transferred to https://github.com/phyloref/organization/projects/1.

These project goals can be broken down into a series of software components. I summarize them here, and then provide a thorough description of each software component in the following sections. I measure progress on each component through two metrics:

 - Specific aims and goals are high-level requirements taken from the project proposal or added subsequently by project personnel. They are intended to be used as a checklist to show how close we are to meeting the overall expectations of our project.
 - User stories describe individual features that are necessary to make these software components usable and valuable to users, and show how well we understand upcoming requirements. They are intended to be converted to Github issues and form the basis of unit tests.

| Component                               | Status         | Specific aims | User stories | Complete by  |
| --------------------------------------- | -------------- | ------------- | ------------ | ------------ |
| Phyloreferencing test suite             | In development | 0/5           | 0/1          | January 2018 |
| Phyloreferencing Python library         | In development | 3/6           | 2/5          | January 2018 |
| Phyloreferencing Java library           | Prototyping    | 2/4           | 0/3          | January 2018 |
| Phylogeny to OWL conversion tool        | In development | 1/4           | 1/4          | January 2018 |
| Phyloreferencing specification          | Prototyping    | 4/22          | 0/12         | March 2018   |
| Phyloreference curation tool            | → January 2018 | 0/4           | 0/1          | March 2018   |
| Phyloreference interface for Regnum     | → March 2018   | 0/0           | 0/3          | July 2018    |
| Phyloreference navigator and query tool | → March 2018   | 0/6           | 0/14         | July 2018    |

The component statuses listed above are in the following sequence:

  1. **Not started**: the estimated start date is listed.
  2. **Planning**: the component is being scoped, either in this document or as a separate document or blog post.
  3. **Prototyping**: a prototype software tool is being developed that acts as a proof-of-concept and suggests the best way to develop this tool.
  4. **In development**: the prototype is being expanded to a fully documented, well-designed software program.
  5. **Testing**: a potential release is ready and is being tested by users inside and outside the project. A comprehensive test suite might be added at this stage.
  6. **Complete**: all planned development has taken place, the software has been tested and has been used by users outside of the project.