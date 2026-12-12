# Round 15: Facebook Reply Layer Capture

Captured: December 10, 2026, between 2:46 PM and 2:48 PM Central (America/Chicago), through the Facebook connector CLI (/opt/hatch/bin/facebook-cli), read only. No post, comment, reaction, or message was made.

Purpose: the three public Facebook posts below were captured in earlier rounds (Round 5 Lane AL and Round 6 Lane AR), but their comment replies were never captured. This round captures the full comment layer, top level comments and every nested reply the connector returns.

## Method

For each post: `post read` to confirm the post, then `post comments read --post-id <post id> --limit 20` for the top level comments. No top level read returned a paging cursor, so each top level set was exhausted in one call.

Key finding on method: the connector's top level comments read does not itself nest replies, but it returns a reply_count on each comment, and running `post comments read --post-id <comment id>` on a parent comment returns that comment's replies. Every reply returned in this pass carried reply_count 0, so no thread runs deeper than one reply level. Replies were fetched for every parent comment whose reply_count was above zero, and the count returned matched the reply_count in every case.

Names: the connector returns no author field on individual comments or replies. Where a reply read was run, the connector's response summary names the parent comment's author; that name is recorded in the files as the parent comment's author, sourced to the connector summary. For parent comments with zero replies, no author name was returned anywhere and the files say so. Reply authors are never named in the connector returns; the names inside reply texts are tags (the person addressed), not authorship, and the files present them that way.

Labels: anything a comment says about the Lipskis case is Alleged in a source. These comments are evidence of what was said, not of what happened.

Scrub: two comments in this capture were authored by the case tipster, and two replies tag her name and profile ID. Under the standing scrub rule her name, phone, email, and profile ID appear nowhere in these files. Those two parent comments are recorded with the author withheld, and the two replies carry a withheld marker in place of the tag. Her phone number and email address did not appear in any connector return in this pass.

## The three posts and coverage

### 1. Springfield Leaks
- Post ID: 1014472660718401
- Page owner ID: 100064670292751
- URL: https://facebook.com/100064670292751/posts/pfbid0PAR1656iXcGv1zBk8aoyxApKuVypRFEoSSpcxM7LnK8QetjCTS7wAMmBHVRexC3el/
- Posted: February 6, 2025, 3:14:41 PM Central
- Post record comment count: 16
- Captured: 16 top level comments, 30 replies. The reply_counts on the 16 comments sum to exactly 30, and all 30 were returned.
- Platform summary count seen in Round 6 (46 total) reconciles exactly: 16 top level plus 30 replies.
- File: springfield-leaks-replies.md
- Coverage: complete. No wall hit.

### 2. Midwest Crime Ledger
- Post ID: 122156861487206304
- Page owner ID: 61586189141913
- URL as returned by this pass: https://facebook.com/61586189141913/posts/pfbid02frLrrL4B5HYJVnJmsruNd3LhtasddreRbGnHdnQWhb5ofiQMTdEVroLifsRm7mJdl/
- URL form in the Round 5 and Round 6 captures, same post ID: https://facebook.com/61586189141913/posts/pfbid0bzu9ff8MDypP37dtHFPYLBdzhtMgtU6DZ4bja631yMe2LE7aG8XA6FF3stjxTHVwl/
- Posted: October 24, 2026, 7:49:57 PM Central
- Post record comment count: 11
- Captured: 11 top level comments, 10 replies. The reply_counts on the 11 comments sum to exactly 10, and all 10 were returned.
- Platform summary count seen in Round 6 (21 total) reconciles exactly: 11 top level plus 10 replies.
- File: midwest-crime-ledger-replies.md
- Coverage: complete. No wall hit.

### 3. American Dread
- Post ID: 122167268558990867
- Page owner ID: 61579726018372
- URL as returned by this pass: https://facebook.com/61579726018372/posts/pfbid0tWLz9gXc5ZudBA6bASkGXoY4Pui2PYHtgTMxJUMNhEKLWHCBY2avA7Cd2KNqC8Ucl/
- URL form in the Round 6 capture, same post ID: https://facebook.com/61579726018372/posts/pfbid02x3zB4r9xvrPX83tYdhGrJorD9AhLHTfLbXGVhVfrQU9mi1GsbNMTUxX6Ui7mYQQ7l/
- Posted: August 23, 2026, 12:20:22 AM Central
- Post record comment count: 22
- Captured: 20 top level comments, 19 replies. The reply_counts on the 20 comments sum to exactly 19, and all 19 were returned.
- The post is a general call for unsolved cases; only one top level comment concerns the Lipskis case (comment 935445472282816), and its single reply is captured in full in the file.
- Count note, stated exactly: the connector returned 39 items (20 top level plus 19 replies). The post record's own comment count is 22, which matches neither figure. The platform summary count seen in Round 6 was 42, three more than the 39 items returned here. No connector read returned those 3; they may be deleted or hidden comments, or a platform counting difference. That residue of 3 is the only part of this round left for a device browser pass, and only if the parent wants the displayed thread scrolled against the capture.
- File: american-dread-replies.md
- Coverage: every comment and reply the connector returns is captured; the displayed count discrepancy of 3 is noted above. No wall hit.

## What remains for a device browser pass

- Springfield Leaks: nothing. The reply layer is captured in full and reconciles to the platform total.
- Midwest Crime Ledger: nothing. The reply layer is captured in full and reconciles to the platform total.
- American Dread: only the 3 item gap between the platform summary count (42) and the connector returns (39), if a visual scroll check is wanted. The connector cannot show deleted or hidden comments.
- All three posts: commenter profile pictures, reaction counts per comment, and any comment edited since posting are not returned by the connector and were not captured; a device browser pass would be needed for those, and none was ordered in this round.
