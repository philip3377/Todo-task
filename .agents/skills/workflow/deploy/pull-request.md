# Deliver a change for review

In this workflow, deploy means handing a verified change to a reviewer. Read `delivery_mode` from the workspace configuration. For `local_only`, an unrecognized mode or a run without a publication request, return the scoped diff and verification results locally. For `on_request`, follow these steps when the user requests publication.

1. Confirm that the final diff matches the approved plan and that the Testing Step recorded results and gaps. Keep unrelated workspace edits out of the review.
2. Confirm the destination, target revision or branch, and authorization for publishing. If authorization is missing, give the human the proposed publishing details before requesting approval.
3. When authorized, publish through the configured workflow. Include the task, expected behavior, implemented change, checks and results, and remaining verification gaps.
4. Verify that the review request exists at the intended destination. Give the reviewer its link and status. The human owns the merge decision.

If publishing is blocked, preserve the local changes and report the specific blocker and which step remains pending.
