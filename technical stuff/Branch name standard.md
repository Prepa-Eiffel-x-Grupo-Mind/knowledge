# Standard

A standard for branches is a way a team organizes to decide how to name their branches. This way we can take advantage of the name to track some work or to know easily where we can find some code.

For the standard of this project is as the following.

```
<issue-type>/<issue-id>-<short-description-with-dashes>
```

## \<issue-type\>

It could be:

-   `bug`
-   `story`
-   `task`
-   `sandbox`

### story

A story from the perspective of SCRUM methodology.

Example: [![](https://mind-origin.atlassian.net/rest/api/2/universal_avatar/view/type/issuetype/avatar/10315?size=medium)TC-5: We want people to know a little about the game and then jump to actionDONE](https://mind-origin.atlassian.net/browse/TC-5)

### bug

A bug is an unexpected behavior in our system, expressed in a card with the description of the work to be done.

Example: coming soon.

### task

They are, literally, tasks need to be completed to finish a story.

Example coming soon.

### sandbox

This kind of branches will be used to share code not related directly to the page itself or experiments. See it as a place to play around with our code.

## \<issue-id\>

Is the ID of the issue. You can find it in:

### link of the file

![](attachements/issue%20link.png)

### in the backlog on the left side of the row

![](attachements/backlog%20issue%20id.png)

### in the left bottom corner of the card

![](attachements/sprint%20board%20issue%20id.png)

# Example

This is the card taken as an example: [![](https://mind-origin.atlassian.net/rest/api/2/universal_avatar/view/type/issuetype/avatar/10315?size=medium)TC-5: We want people to know a little about the game and then jump to actionDONE](https://mind-origin.atlassian.net/browse/TC-5)

```
feat/TC-5-home-page
```

# Following the standard

If you follow the standard perfectly, you will see something like this appearing in your card.

![](attachements/issue%20with%20branch%20created.png)