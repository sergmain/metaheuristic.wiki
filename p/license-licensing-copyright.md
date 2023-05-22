---
layout: default
---

# License, licensing, copyright

## Table of contents

- [License and licensing](#license-and-licensing)
- [Copyright](#copyright)
- [How to cite Metaheuristic](#how-to-cite-metaheuristic)

- [to Index](/index)

## License and licensing
Metaheuristic has a dual licensing.

All code in a repository (https://github.com/sergmain/metaheuristic) is licensed under GPL-3.0
Exception is module apps/commons which is licensed under Apache 2 type license.

For commercial use you must buy commercial annual subscription if needed:

| Type of customer (Org or personal)                               | Conditions of using   |
|------------------------------------------------------------------|-----------------------|
| Personal use                                                     | Free to use           |  
| Commercial usage in company owned up to 3 persons\*              | Free to use           |  
| Scientific researches                                            | Free to use\*\*\*\*   |  
| Non-profit organizations                                         | Free to use           |  
| Commercial usage without MHBP, less than 25 Processors\*\*       | Free to use           | 
| Commercial usage with MHBP, one instance of DB per account\*\*\* | Free to use           | 

\* Ownership of company must be directed, ownership via any kind of proxy company is prohibited.  
\*\* Processors are client parts of metaheuristic which are processing tasks.
One instance of Metaheuristic can handle multiply Processors.   
\*\*\* instance of DB is an installation of database in OS, not a scheme or database in term of DLL. 
I.e. - if you want to use multi-tenant option and host all your companies and users in one installation of DB, you have to buy subscription.
Accounts in Main company (ID #1) are excluded from counting.
\*\*\*\* Citing isn't required but we will be glad if you cite Metaheuristic in your paper.   

Commercial usage

| Type of customer (Org or personal)                                  | Annual subscription       |
|---------------------------------------------------------------------|---------------------------|
| All other cases when there are 25 Processors\*\* or more.\*\*\*\*\* | $25k for Dispatcher\*\*\* | 
|                                                                     | $500 per Processor\*\*    | 
|                                                                     | $240 per User\*           | 


\* User is person with distinctive account in db. If person has 2 accounts this is calculated as 2 Users.
Accounts in Main company (ID #1) are excluded from counting.
\*\* Processors are client parts of metaheuristic which are processing tasks.
One instance of Metaheuristic can handle multiply Processors. For using MHBP only, Processors aren't needed.   
\*\*\* Dispatcher is a server part of metaheuristic which is serving all configurations 
and managing the process of assigning tasks to Processors.   

If your installation has lesser that 25 Processors but you need commercial support, 
you can buy it at the same price. 

## Copyright
Innovation platforms LLC, San Francisco, US, 2023


## How to cite Metaheuristic

Please cite this repository if it was useful in your research:

The BibTeX entry for this is:
```text
@misc{metaheuristic,
  author = {Lissner, Sergio},
  title = {Metaheuristic},
  year = {2023},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/sergmain/metaheuristic}},
}
```
