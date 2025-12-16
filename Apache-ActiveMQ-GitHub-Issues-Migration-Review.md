This is my (Justin Bertram) review of the proposal to migrate the ActiveMQ project from Jira to GitHub for managing issues. I have not yet established an opinion on migrating, and I am not trying to convince anyone one way or the other. My goal here is to present facts and spark discussion around the following questions:

 - What are the problems with Jira?
 - How are those problems addressed by GitHub Issues?
 - What are the challenges of migrating?

## Proposals

From Matt Pavlovich:

> The tools and platform available to Apache projects via GitHub eliminate the busy work of keeping up with accounts and having to define and agree on any type of rubric — less is best. GitHub also gives us the ability to quickly review an account for validity, age of the account, and other project contributions, etc. This would reduce the workload on ActiveMQ PMC members and lower the barrier for users to start engaging with the ActiveMQ community— win-win!

From JB Onofré:

> Moving from Apache Jira to GitHub Issues. Several Apache projects already use GitHub Issues. At OPS4J we also migrated from Jira to GH Issues. We were able to import everything from Jira without losing data. I think it would also be a good opportunity to do some cleanup, maybe starting with only tickets for 6.x.

## Jira

Jira is an industry standard issue tracking tool. It's used by many (if not most) Apache projects. The ActiveMQ project has been using Jira since the [first issue](https://issues.apache.org/jira/browse/AMQ-1) was created almost two decades ago now. It is used strictly for issue tracking (i.e. no project planning, agile tools, etc.), and it has served well in that capacity.

Apache Jira has solid integration with GitHub. This includes:

 - Whenever a new pull request is sent to an Apache GitHub project where the Jira ID is present in the commit message then a link is automatically created on the corresponding Jira. 
 - If the pull-request is merged, a comment is automatically made on the corresponding Jira which includes the commit's ID, author, and message.
 - When an event happens on the PR (e.g. comment, merge, etc.) a entry is made in the "Work Log" on the corresponding Jira.

Here's an example of the PR integration: 

<img src="jira-github-integration1.png" width="75%" height="auto">

Also, GitHub will pattern-match and automatically link Jira IDs back to Apache Jira. This works in comments on pull-requests, e.g.:

<img src="jira-github-integration2.png" width="75%" height="auto">

On individual commits, e.g.:

<img src="jira-github-integration3.png" width="75%" height="auto">

When looking at a repo, e.g.:

<img src="jira-github-integration4.png" width="75%" height="auto">

And when looking at a list of commits, e.g.:

<img src="jira-github-integration5.png" width="75%" height="auto">

### What's Wrong with Jira?

The main problem with Jira is not actually with Jira, per se. The problem is with Jira _user management_. In order to curtail spam [Apache Infra has delegated user account approval to individual projects](https://infra.apache.org/blog/jira-public-signup-disabled.html). This means that in order for users to get a Jira account they must fill out [this form](https://selfserve.apache.org/jira-account.html), and the relevant contents of that form are then submitted to the corresponding PMC for approval. A PMC member must review those details and determine whether or not the request is valid.

This approach has two main drawbacks:

 - Extra work for the PMC
 - Extra hassle for end-users that must prove they are legitimate

The ActiveMQ PMC has been managing this process with the aforementioned [web form](https://selfserve.apache.org/jira-account.html) since March 2023. Here's an activity breakdown by month since then:

| Month-Year    |    Requests       |   Rejections    |   Approvals  |
|---------------|-------------------|-----------------|--------------|
| March-23      |       15          |       6         |       7      |
| April-23      |       14          |       8         |       6      |
| May-23        |       15          |       8         |       7      |
| June-23       |       18          |      10         |       8      |
| July-23       |       22          |      14         |       8      |
| August-23     |       19          |      15         |       4      |
| September-23  |       20          |      17         |       3      |
| October-23    |       14          |       7         |       7      |
| November-23   |       24          |      15         |       9      |
| December-23   |        9          |       4         |       5      |
| January-24    |       19          |      13         |       6      |
| February-24   |       16          |      11         |       5      |
| March-24      |       13          |       5         |       8      |
| April-24      |       18          |       5         |      13      |
| May-24        |       18          |       5         |      13      |
| June-24       |       13          |       1         |      12      |
| July-24       |       12          |       7         |       5      |
| August-24     |       12          |       7         |       5      |
| September-24  |       19          |      10         |       9      |
| October-24    |        9          |       4         |       5      |
| November-24   |       10          |       3         |       7      |
| December-24   |        5          |       0         |       5      |
| January-25    |       10          |       5         |       5      |
| February-25   |        8          |       4         |       4      |
| March-25      |        7          |       4         |       3      |
| April-25      |       14          |       6         |       8      |
| May-25        |       12          |       3         |       9      |
| June-25       |        9          |       8         |       1      |
| July-25       |       17          |      11         |       6      |
| August-25     |        8          |       7         |       1      |
| September-25  |        2          |       2         |       0      |
| October-25    |        9          |       2         |       7      |
| November-25   |        6          |       1         |       5      |
| December-25   |        1          |       0         |       1      |
| **Totals**    |    **437**        |    **228**      |    **207**    |

That's an approval rate of 47%. It's not clear to me whether this rate is actually high or low. I know from discussions with Apache Infra that they at least had a [captcha](https://en.wikipedia.org/wiki/CAPTCHA) in place to mitigate spam and it was still overwhelmed eventually leading to where we are today. To be clear, **most** of the rejections came from vague requests which lacked enough specificity to distinguish from spam.

I have serviced the vast majority of these requests, and I probably spent about 1 minute on each request on average. With 437 requests over the course of 34 months that's less than 13 minutes a month which is pretty negligible to me.

## Why Use GitHub Issues?

GitHub is an extremely popular platform for hosting Git repos. At first, GitHub only supported a web interface for working directly with Git repos themselves. However, over time they've implemented additional features like issue tracking, for example. The issue tracking feature (known as "GitHub Issues") is simple and effective. A handful of Apache projects have migrated to it in total or in part (e.g. only for specific repos).

That said, the _main_ (although not the only) reason GitHub Issues is view here is as a way to _eliminate the need for the PMC to validate Jira account requests_. By forcing users to have a GitHub account rather than a Jira account in order to report issues the PMC no longer needs to be in the loop. Although spam is still possible on GitHub there is [an existing process](https://docs.github.com/en/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam) to deal with it.

## Migration Challenges

The most basic risks of migrating are the learning curve and the potential inability to perform the same tasks in roughly the same way.

### Categorizing Issues

As a daily user of Jira the first thing I noticed when I started looking more closely at GitHub Issues is that there are very few "fields" for an issue. In Jira you have fields like the following:

 - Details
     - Type (e.g. Bug, Feature Request, Improvement, Dependency Upgrade, Task, Test, Wish)
     - Priority (e.g. Trivial, Minor, Major, Critical, Blocker)
     - Affects Version/s
     - Component/s
     - Labels
     - Status (e.g. Open, In Progress, Reopened, Resolved, Closed)
     - Resolution (e.g. Unresolved, Fixed, Duplicate, Invalid, Not a Bug, Won't Fix, Abandoned, etc.)
     - Fix Version/s
 - People
     - Assignee
     - Reporter
     - Votes
     - Watchers
 - Dates
     - Created
     - Updated

<img src="jira-fields1.png" width="75%" height="auto">

I regularly use many of these fields when working on, searching for, or sorting issues.

GitHub Issues has the following "fields":

 - Open/Closed
 - Author
 - Labels
 - Projects
 - Milestone
 - Assignee

Issues are categorized mostly according to "labels." Labels are completely arbitrary bits of text assigned to issues. The following default labels are available:

 - `bug`
 - `documentation`
 - `duplicate`
 - `enhancement`
 - `good first issue`
 - `help wanted`
 - `invalid`
 - `question`
 - `wontfix`

Many projects don't use these labels but instead use their own (e.g. `defect` intead of `bug`, `feature` instead of `enhancement`, etc.). Each label is assigned a color to help with quick identification. This approach provides great flexibility, but I could also see how it might get pretty messy if lots labels were needed on the same issue (e.g. type, priority, status, component).

ActiveMQ has [15 different Git repos](https://activemq.apache.org/contributing) right now, and I think we would want to standardize the label text and color we used for every one to provide a consistent experience across the project.

One of the benefits of Jira's fields is that a large number of issues can be displayed in an easy to use table format. The table allows one to select the exact columns and save the view for later use. One can also sort issues by any field, bulk edit, etc., e.g.:

<img src="jira-fields2.png" width="75%" height="auto">

GitHub Issues has a [simple and powerful search syntax](https://docs.github.com/en/search-github/searching-on-github/searching-issues-and-pull-requests) similar to Jira's [JQL](https://www.atlassian.com/software/jira/guides/jql/overview#what-is-jql). Custom searches can also be saved for later use, but they aren't as flexible or (in my opinion) as easy to read. There are also some facilities for bulk editing.

### Milestones vs. Versions

GitHub Issues doesn't use versions, per se. It uses "milestones" instead which are not quite the same. It's not clear how the version information will be handled in a migration or how we might associate a GitHub Issue with the version in which it will be fixed.

One GitHub issue cannot be assigned multiple milestones which means that issues needing to be fixed on multiple branches need a new work-flow as compared to current Jira work-flow (which supports multiple "Fix Versions" for any issue).

### Release Notes

In Jira we assign a "Fix Version" to every issue and the generate [release notes](https://issues.apache.org/jira/secure/ReleaseNote.jspa?projectId=12311210&version=12353745) which we link to on the corresponding download page on the website.

GitHub can also [automatically generate release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes), but those release notes aggregate info about _pull requests_ rather than issues.

### Non-portable Users

As I understand it, anything dealing with user accounts will be broken in the migration since there is no correlation between a Jira account and a GitHub account. For example, the _information_ about assignees, reporters, watchers, etc. may make it through a migration (e.g. as a comment on the new GitHub Issue), but those users will stop getting notifications when their corresponding issues are updated, etc. unless perhaps if their Jira and GitHub usernames happen to be the same thing.

### Issue References

Jira issues are referenced with the syntax `<projectName>-<number>` where the `<number>` increases automatically for every new issue created. For example, Classic issue number 123 would be referenced as `AMQ-123` and Artemis issue number 123 would be referenced as `ARTEMIS-123`. It's very simple to identify the project and the specific issue using this syntax, especially when browsing the commit log or a mailing list. As noted previously, these can be automatically linked on GitHub to the corresponding Jira issue when such references appear in PRs, the commit log, etc.

GitHub Issues use a similar numbering scheme but the numbering is _shared_ between issues and pull requests which means the references in GitHub will be somewhat ambiguous since `#123` might reference an issue _or_ a pull request. References use the following syntax:

| Linked issue | Syntax | Example |
|--------------|--------|---------|
|Issue in the same repository | `#<number>` | `#123` |
|Issue in a different repository | `<owner>/<repo>#<number>` | `apache/activemq#123`

These references are a key component of the commit messages in most, if not all, our Git repos. We'll need to nail down exactly what syntax those references should use.

### Issue Requirement

Currently we require a Jira issue to be created for any but the most trivial change. Should we still require a corresponding GitHub Issue for any but the most trivial PR?

### Issue Tracker Proliferation

We currently have [15 active GitHub repos](https://github.com/orgs/apache/repositories?language=&q=activemq&sort=&type=all) and [6 Jira projects](https://activemq.apache.org/issues). Here's how they map:

 - [AMQ](https://issues.apache.org/jira/projects/AMQ)
   - [activemq](https://github.com/apache/activemq.git)
   - [activemq-protobuf](https://github.com/apache/activemq-protobuf.git)
 - [NMS](https://issues.apache.org/jira/projects/AMQNET)
   - [activemq-nms-api](https://github.com/apache/activemq-nms-api.git)
   - [activemq-nms-amqp](https://github.com/apache/activemq-nms-amqp.git)
   - [activemq-nms-ems](https://github.com/apache/activemq-nms-ems.git)
   - [activemq-nms-openwire](https://github.com/apache/activemq-nms-openwire.git)
   - [activemq-nms-openwire-generator](https://github.com/apache/activemq-nms-openwire-generator.git)
   - [activemq-nms-msmq](https://github.com/apache/activemq-nms-msmq.git)
   - [activemq-nms-stomp](https://github.com/apache/activemq-nms-stomp.git)
   - [activemq-nms-xms](https://github.com/apache/activemq-nms-xms.git)
   - [activemq-nms-zmq](https://github.com/apache/activemq-nms-zmq.git)
 - [CMS](https://issues.apache.org/jira/projects/AMQCPP)
   - [activemq-cpp](https://github.com/apache/activemq-cpp.git)
 - [AMQCLI](https://issues.apache.org/jira/projects/AMQCLI)
   - [activemq-cli-tools](https://github.com/apache/activemq-cli-tools.git)
 - [OPENWIRE](https://issues.apache.org/jira/projects/OPENWIRE)
   - [activemq-openwire](https://github.com/apache/activemq-openwire.git)
 - [AMQWEBSITE](https://issues.apache.org/jira/projects/AMQWEBSITE)
   - [activemq-website](https://github.com/apache/activemq-website.git)

If we migrate to GitHub Issues then all 15 repos will have their _own_ issue tracker. This would likely be problematic at the very least for NMS repos because it will be hard for users to know exactly which of the 9 trackers to use. One way to deal with this would be to retire five of the repos that haven't seen use in awhile (i.e. `ems`, `openwire-generator`, `msmq`, `stomp`, `xms`, `zmq`).

This tracker proliferation may also make it more difficult to stay on top of issues since it will require visiting more individual trackers.

### Jira Cleanup

As I understand it, during migration the relevant Jira projects will become read-only and open issues in those projects will be migrated to GitHub Issues with links going both ways (i.e. from Jira to GitHub and from GitHub to Jira). We will almost certainly want to clean-up our Jira projects as much as possible before this migration. Here's a breakdown of the open issues by project:

 - [AMQ](https://issues.apache.org/jira/issues/?jql=project%20%3D%20AMQ%20AND%20status%20in%20(Open%2C%20%22In%20Progress%22%2C%20Reopened)%20AND%20resolution%20%3D%20Unresolved) - 554
 - [AMQNET](https://issues.apache.org/jira/issues/?jql=project%20%3D%20AMQNET%20AND%20status%20in%20(Open%2C%20%22In%20Progress%22%2C%20Reopened)%20AND%20resolution%20%3D%20Unresolved) - 66
 - [AMQCPP](https://issues.apache.org/jira/issues/?jql=project%20%3D%20AMQCPP%20AND%20status%20in%20(Open%2C%20%22In%20Progress%22%2C%20Reopened)%20AND%20resolution%20%3D%20Unresolved) - 46
 - [AMQCLI](https://issues.apache.org/jira/issues/?jql=project%20%3D%20AMQCLI%20AND%20status%20in%20(Open%2C%20%22In%20Progress%22%2C%20Reopened)%20AND%20resolution%20%3D%20Unresolved) - 1
 - [OPENWIRE](https://issues.apache.org/jira/issues/?jql=project%20%3D%20OPENWIRE%20AND%20status%20in%20(Open%2C%20%22In%20Progress%22%2C%20Reopened)%20AND%20resolution%20%3D%20Unresolved) - 10
 - [AMQWEBSITE](https://issues.apache.org/jira/issues/?jql=project%20%3D%AMQWEBSITE%20AND%20status%20in%20(Open%2C%20%22In%20Progress%22%2C%20Reopened)%20AND%20resolution%20%3D%20Unresolved) - 0

At over 670 total issues, this represents a sizable chunk of work. That said, such a migration might provide a much needed impetus to deal with the clutter that has accumulated over the years.

### Future Considerations

 - Do we want to eventually move from away from mailing lists for community interaction to [GitHub Discussions](https://github.com/features/discussions)?
