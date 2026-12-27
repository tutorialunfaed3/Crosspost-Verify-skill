# Verify destinations, upload budgets, crossposts and failed schedules

## Verify the destination identity and gate identity changes

- Confirm the signed-in account, channel or Page name and handle match the intended destination before uploading or publishing to it, whether the route is a connector, automatic sharing or a browser upload to a network without a connector.

- Treat an unanswered question about which account holds the destination as blocking that destination, even when the user answers a different part of the plan, and let only the destinations already confirmed proceed in the meantime.

- Stop before upload when the signed-in destination carries a different name, and never publish to the differently named account as a placeholder, rename it, or create the intended channel without the user choosing that route.

- Never submit a saved password again after the service rejected it once in the same task, and report the rejection with the exact choices that unblock it, such as updating the login through secure entry, signing in personally, or taking the upload over manually.

- Hand over a complete manual upload kit when the user takes a blocked destination over, and stop that destination work at once instead of retrying sign-in or upload routes in the background.

- Treat a general tidy or complete the profile instruction as covering artwork, description and settings only, never the channel or Page name, handle or username, and change an identity field only after the user explicitly confirms the exact old-to-new value.

- Check the service change-frequency limit before any identity change and state the lockout it would create, since a published rename can block restoring the old name for days or weeks, and do identity changes last or as their own task so a correction can still stop them.

- Relay a mid-task correction about an identity field to the running delegate at once and verify whether that field was already published before continuing the rest of the tidy, and carry the excluded identity fields in the delegation brief itself.

## Budget uploads against the daily destination limit

- Count uploads per destination before a multi-item release day, including uploads already made that day and every planned item, with a full video and its short or teaser counting as separate uploads where the destination treats them that way.

- Compare that count with any daily upload limit already observed on that account, and treat an observed limit as account-specific until the service states a general one, since verification state can change the ceiling.

- Warn the user before starting a run that would pass a known limit, and agree how the remainder spreads across following days or whether they choose the service verification route, rather than discovering the limit at a rejected upload mid-run.

- When a daily limit is hit unexpectedly, stop that destination only, let the other destinations continue, and present the wait or verify choice plainly. Never start identity verification without the user explicitly choosing it.

- Queue every item the limit defers with its destination and planned date and time, report the queue to the user, and keep counting later same-day items against the same budget so a later episode does not walk into the same rejection unannounced.

## Choose the route that crossposts reliably

- Follow the posting route the user has chosen for the account, and supply captions and media packs for manual posting when the user posts by hand.

- Treat a scheduled crosspost as unreliable until it proves otherwise on the account, since scheduled crossposts have been observed to lag about 96 minutes or fail to arrive while manual posts on the source network arrived promptly.

- Prefer a manual source post over a scheduled source post when arrival time matters for a deadline and the user agrees, and verify the destination copy soon after the user posts.

- Leave automatic sharing switched on during any cleanup, and check the programme terms before touching a sharing setting, since cancelling a scheduled item and switching sharing off are different actions with different effects.

## Verify the source post soon after its slot

- Schedule a verification check about 15 minutes after each scheduled slot, using `cron.add`, and read the source post back from the source network.

- Check in the same turn when the user reports a manual post or asks whether a post arrived or was commented on, instead of waiting for the next periodic watch check.

- Compare the published caption with the approved caption word for word, since a scheduled post can publish with an empty or mismatched caption.

- Fix an empty or mismatched caption with the caption edit in the source connector doc, restoring the exact approved caption, and confirm the stored caption from the result.

- Report the source post as live with its link once the read-back matches the approved post.

## Tell lag apart from failure

- Track the destination copy separately from the source post, and report source live and destination pending as different states.

- Recheck the destination timeline around 100 minutes after the slot when a scheduled destination copy is missing at the first check, since crossposting can lag well past the source publish time.

- Check the destination timeline right after a manual source post is confirmed, and recheck about 15 minutes later if the copy is still missing.

- Treat a scheduled crosspost as failed, not merely late, when the destination copy is still missing at the roughly 100 minute recheck.

## Recover a failed scheduled crosspost

- Say plainly which slot failed and what the checks showed.

- Ask the user to cancel or delete the scheduled source item in the source app before any replacement, since the connector cannot list, edit or cancel scheduled content and the original could publish later as a duplicate.

- Recover by reposting manually on the source network so automatic sharing carries the copy to the destination, after checking the destination timeline again right before the repost.

- Offer a manual destination post only when the user prefers a destination native copy or a manual source repost is not possible.

- Schedule a replacement through the same scheduled route after a total failure only when the user chooses that route again with an exact time.

- Agree one exact recovery time with the user when an immediate repost is not possible, and keep the remaining slots unchanged.

- Stop the scheduled slot verification chain and switch to manual post verification and timeline checks when the user takes over posting manually.

## Report both destinations

- Send the source link and the destination link separately once each copy is live.

- Name any destination that failed, what the checks showed, and the recovery route the user chose.

- Complete any approved follow-up tied to arrival, such as a comment the user approved for the destination copy, in the same active period once the destination copy is live, and confirm it.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for scheduling feed media, reading published posts back and editing published captions.

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for timeline checks that confirm whether a crossposted copy arrived.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep the next morning first slot free as the standing recovery opener when the day schedule is full, so a stuck evening slot never needs same-night chasing.

- Test the chosen posting route with one low-stakes post before a deadline day, so route reliability is proven before arrival time matters.

- Post directly to the destination network after the lag recheck when the user prefers a destination native copy over waiting for the crosspost.
