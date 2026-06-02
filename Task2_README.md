# Task 2 - n8n API Integration Workflow

## Workflow Name

Task2_HackerNews_Digest_RajDutta

## APIs Used

This workflow uses the public Hacker News Algolia API. The first API endpoint is:

`https://hn.algolia.com/api/v1/search?tags=front_page`

This endpoint fetches current Hacker News front-page stories. The second API endpoint is:

`https://hn.algolia.com/api/v1/items/{objectID}`

This endpoint is used to fetch detailed information for each selected story. The final output is sent to Discord using a Discord Webhook credential inside n8n.

## Why I Used These APIs

I chose the Hacker News Algolia API because it is free, public, stable, and easy to test without complex authentication. It provides real-time story data such as title, author, points, URL, and object ID. This made it suitable for building a simple but useful automation workflow. Discord was used as the notification channel because it is easy to integrate with n8n and is useful for sending team updates or alerts.

## Workflow Summary

The workflow starts with a Schedule Trigger that runs every 1 hour. It then calls the Hacker News front-page API and receives a list of stories. A Code node selects only the top 5 stories and keeps the important fields: object ID, title, points, author, and URL. After that, the workflow calls the second Hacker News API endpoint for each selected story to fetch more detailed data. Another Code node formats the result into a readable digest.

## Transformation Logic

The transformation step filters the API response and keeps only the top 5 stories. It then prepares a clean digest containing the story title, points, author, and URL. This makes the raw API response easier to read as a short notification message.

## Conditional Branch

The IF node checks whether the top story has more than 100 points. If the score is greater than 100, the workflow sends a “High Activity Hacker News Digest” message to Discord. Otherwise, it sends a “Normal Hacker News Digest” message.

## Error Handling

The HTTP Request nodes have retry enabled, so temporary API failures are retried before the workflow continues. The Code nodes also check whether valid story data exists. If no stories are found or the response is invalid, the workflow creates a fallback error message instead of silently failing. This fallback message is still routed to Discord, so the issue becomes visible to the user.
