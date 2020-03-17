_This was completed on xx date by xx._

## Problem statement

## Our vision
# Key scenarios
For more about what we know about our users from user research see our [user types](https://github.com/ONRR/doi-extractives-data/blob/research/research/00_UserTypes/00_UserTypes.md).

### Operator (Reporter)
### Payor
### Production (Internal)
### Royalty (External)
### Compliance (Internal)

## Product Goals _UPDATE WITH ONRR.GOV INFORMATION
| Goal                                                                                                          | Outcome                                                                                                                                                                                                             | Relevant scenarios            |
|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
|                                                                      |                                                                                                                                                                                 |  |
|                                              | .                                                                                                                                                                  | 1, 2, 6, 7, 8, 10             |
| Data can be broken out by geography (state, county).                                                          | Users can understand what’s going on for the locations they care about.                                                                                                                                             | 1, 4, 6, 9, 10                |
| Information about the context of the data and leasing process is available to help users understand the data. | Users can learn about how the government manages energy and mineral resources and tie that knowledge to the data.                                                                                                   | 4, 5, 8, 9, 10                |
| Data can be broken out by commodity.                                                                          | Users can understand what’s going on for the commodities they care about.                                                                                                                                           | 1, 4, 7, 8                    |
| Production data is available.                                                                                 | Users understand how much energy and mineral production occurs on public lands.                                                                                                                                     | 1, 4, 9, 10                   |
| Disbursements data is available.                                                                              | Local governments can determine if the money they received was properly distributed by federal and state governments.                                                                                               | 1, 2, 4, 6                    |
| Company level data is available.                                                                              | Users can hold individual companies accountable.                                                                                                                                                                    | 3, 7, 8                       |
| Monthly data is available.                                                                                    | Users can understand what is going on in the short-term.                                                                                                                                                            | 3, 4, 6                       |
| Users can spot and understand trends in the data.                                                             | Users can understand what is going on over time.                                                                                                                                                                    | 6, 10                         |
| Users can find a specific number.                                                                             | Users can tie data to the things that are important to them.                                                                                                                                                        | 1, 2                          |
| GOMESA data is available.                                                                                     | Gulf state representatives can forecast budget allocations based in part on GOMESA disbursements to their state.                                                                                                    | 2, 6                          |
| Revenue data is available.                                                                                    | Users can determine if the public is receiving a fair return from energy and mineral extraction on U.S. lands and waters.                                                                                           | 1, 3                          |
| Data can be broken out by revenue type.                                                                       | Users can understand what phase of the production process revenue comes from.                                                                                                                                       | 1, 3                          |
| Lease or well level data is available.*                                                                       | Individuals and groups who live near leased federal and Native American lands can see what is being produced where and how much revenue is generated to evaluate the impact on their local economy and environment. | 8, 10                         |
| People don’t contact DORC, FOIA, or analysts at other agencies to pull numbers that are available on the site. | Users are able to quickly find needed data. The government is able to use resources more efficiently.                                                                                                               | 2, 6                          |
| Sales data is available.*                                                                                     | Users can find sales volumes and values, which they can use to understand trends and make projections.                                                                                                              | 3                             |
| Users can pull numbers without having to download data sets.                                                  | Users can quickly find numbers for a report or publication.                                                                                                                                                         | 1                             |
| Users can easily share numbers they’ve found on the site.                                                     | Users can easily spread the information to others and act as liaisons.                                                                                                                                              | 2                             |
| Users can easily verify numbers against other sources.                                                        | Users trust the data.                                                                                                                                                                                               | 2                             |
| Venting and flaring data is available.*                                                                       | Users can identify where waste occurs.                                                                                                                                                                              | 8                             |
| Calendar year data is available.                                                                              | Users don’t have to figure out what our fiscal year is.                                                                                                                                                             | 3                             |
| We properly label and explain the scope of the data, including the date range.                                | Users understand the date range for the data they’re viewing.                                                                                                                                                       |                               |
| Users can download the data.                                                                                  | Users can manipulate the data themselves for use in charts and reports or to combine with other data.                                                                                                               | 6                             |

*Not currently available on the site.



## What we are _not_ trying to do

<table class="table table-bordered table-hover table-condensed">
<tbody>
<tr>
<th>We won’t try to...</td>
<th>Because...</td>
</tr>
<tr>
<td>Tell people what’s important about it, e.g.: <ul><li>Argue for specific policy</li> <li>Show data in ways that tell stories supporting specific policy goals</li></td>
<td>It’s our job to present the data in such a way as to inform public debate and policy decisions, not to define them. The data and context should be an accurate accounting of activities, not priorities.</td>
</tr>
<tr>
<td>We won’t provide data that could expose PII (Personally Identifiable Information) or violate trade secrets or trust responsibilities, e.g.: <ul><li>Granular price data</li><li>Revenue data for individual leases</li> <li>Payment details</li><li>Detailed tribal disbursements</li></ul></td>
<td>Our work needs to comply with federal law in every way. Exposing data that could be used to personally identify individuals, expose trade secrets, or undermine trust responsibility may violate federal law and risks the integrity of the product and the DOI as a whole.</td>
</tr>
<tr>
<td>Explain how to go through the leasing and reporting process to companies.</td>
<td>Our product reports production and revenue data for extractive activity on federal land, but it is not meant to be a guidebook for navigating the process of bidding and leasing federal land for the purpose of production. Other agencies (viz. BLM and BOEM) manage the bidding and leasing process for extractive activity on federal lands and waters and are in a better position to describe and support that process for interested parties.</td>
</tr>
<tr>
<td>Go beyond energy and minerals revenue (e.g. grazing revenue; Forest Service revenue)
</td>
<td>It is risky to dilute the focus of the NRRD site beyond extractives because: <ul><li>It becomes increasingly difficult for users to understand and navigate the content</li> <li>We have limited or no access to data outside of ONRR</li></td>
</tr>
</tbody></table>

## Risks

<table>
<tbody><tr>
<th>Description</td>
<th>How we might mitigate</td>
<th>Criticality</td>
</tr>
<tr>
<td>It is challenging for users to discern the scope of the site and what data they can find.</td>
<td><ul><li>Make sure everything on the site contributes toward the product vision</li> <li>Figure out how all the pieces fit together and design the structure of the site holistically <li>Be willing to add and remove content as needed to ensure the site accomplishes the product vision</li></ul></td>
<td>High</td>
</tr>
<tr>
<td>Our work on NRRD relies heavily on fundamental support from the specific individuals currently in leadership positions at DOI. If that leadership were to change, it’s unclear if that support will remain.</td>
<td><ul><li>Continue evangelizing the value of what we’re doing to DOI leadership</li> <li>Identify new opportunities to share successes within the org</li><li>Show DOI leaders how this work is part of ONRR’s core mission</li></ul></td>
<td>High</td>
</tr>
<tr>
<td>A significant portion of the technical team members are term-limited, and the prospect of hiring new permanent, remote team members is unlikely.</td>
<td><ul><li>Continue to train and pair with permanent ONRR team members to build their technical skills and confidence</li> <li>Devise a long-term plan for ad-hoc technical support (contractors, etc)</li> <li>Keep the scope of the site small but high-value, to minimize maintenance needs while demonstrating value to the org.</li> <li>Continue to drive home the value of NRRD to help build support for funding and staff.</li> <li>Build the site to be sustainable and maintainable with minimal technical resources.</li></ul></td>
<td>High</td>
</tr>
<tr>
<td>Lack of IT support for in-house technology expertise, open source development, and agile/iterative processes.</td>
<td><ul><li>Make sure our team is involved in other IT projects that affect our work (e.g. data governance)</li> <li>Continue building alliances and relationships across silos</li><li> Continue to seek creative compromises with IT</li></ul></td>
<td>Medium</td>
</tr>
<tr>
<td>ONRR team being pulled in several directions/having a lot of other responsibilities beyond NRRD.</td>
<td><ul><li>Taking on onrr.gov will take a lot of our resources.</li> <li>Team could also be pulled away to support FACA committees and other special projects.</li></ul></td>
<td>Medium</td>
</tr>
<tr>
<td>Silos at ONRR make collaboration challenging, and could reduce support for the project.</td>
<td><ul><li>Find small, low-risk opportunities to collaborate and build trust, and build upon those (e.g. trainings/brown bags, joint user research, etc)</li> <li>Advocate to leadership for more collaboration opportunities across parts of the org</li><li>We get our data from multiple groups and have to duplicate efforts to work with separate groups.</li></ul></td>
<td>Medium</td>
</tr>
<tr>
<td>Difficulties obtaining data from other parts of DOI or outside DOI.</td>
<td><ul><li>Identify what outside data we rely on now, and are likely to in the future, and where we get that data, to assess risk and decide how we strengthen those sources</li> <li>Prioritize what external data we need to achieve our vision in the first place</li> <li>If the DOI data integration effort comes to fruition, that may help</li> <li>Build alliances with other Bureaus</li></ul></td>
<td>Medium</td>
</tr>
<tr>
<td>Unmitigated technical debt can become overwhelming and unnecessarily drive team priorities unless managed as we go along.</td>
<td><ul><li>Explicitly identify high-risk dependencies and debt, and prioritize mitigation accordingly</li> <li>Reduce complexity wherever possible</li> <li>Upgrade our hardware and software within ONRR more generally so we have a more modern environment to work with</li> <li>Stay up to date on current technologies</li> <li>Invest a substantial amount of development time mitigating technical debt</li></ul></td>
<td>Medium</td>
</tr>
<tr>
<td>User-centered design is challenging when it’s difficult to find users to participate in research when government legal requirements create barriers.</td>
<td><ul><li>Constant cold emailing potential participants.</li> <li>Finding groups where our potential users congregate to partner with.</li></ul></td>
<td>Medium</td>
</tr>
<tr>
<td>Department priorities sometimes conflict with researched user needs, which affect design decisions.</td> <td><ul></li> <li>Outreach and education about user-centered design.</li> <li>Outreach and education about user-centered design.</li><li>Find creative ways to design for both.</li></ul></td>
<td>Medium</td>
</tr>
</tbody></table>

