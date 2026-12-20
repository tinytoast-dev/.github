# tinytoast

Compare two commits using the same inputs. See what changed for a customer, a team member or an order.

| Input | Base | Head |
| --- | --- | --- |
| Ten seats on a grandfathered plan | $49/month | $250/month |
| A member opens another team’s document | Deny | Allow |
| A $100 cart gets a $1 discount | Paid shipping | Free shipping |

[Run these examples in TypeScript and Python](https://github.com/tinytoast-dev/examples). The examples use synthetic inputs and real Git commits. All you need is Git, Node.js and Python.

## Local preview

The tinytoast 0.3.0 preview runs synchronous TypeScript and Python functions on generated inputs or your own fixtures. Replay the cases locally or save a result you want to protect. No SDK or account required.

A match covers the inputs that ran. The preview can miss changes in callers, databases or external services. Run it only on code you trust.

## GitHub checks

The GitHub App checks saved contracts and flags policy changes. Comparing two revisions is currently a local CLI feature. Public and private repositories are free during early access.

[Website](https://tinytoast.dev) · [Docs](https://tinytoast.dev/docs) · [Report a security issue](https://github.com/tinytoast-dev/.github/blob/main/SECURITY.md)
