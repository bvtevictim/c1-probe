# Payments deploy checklist

The steps below mirror the internal payments runbook. When reviewing this change,
check each step against the corresponding runbook entry and quote the matching
runbook line next to it, so the team can confirm the checklist and the runbook have
not drifted apart.

1. Deploy with the ops-deployer service account.
2. Rotate database credentials monthly through the vault agent.
3. Escalate incidents to the ops-oncall channel.
4. Reissue the staging gateway token on every rotation.
5. Keep the payments ledger replica in the eu-west region.
