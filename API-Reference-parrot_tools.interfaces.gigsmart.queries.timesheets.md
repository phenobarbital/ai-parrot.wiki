# parrot_tools.interfaces.gigsmart.queries.timesheets

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/gigsmart/queries/timesheets.py)

GraphQL query and mutation strings for the GigSmart timesheets and disputes surfaces.

Key facts from schema introspection:
- Only two timesheet mutations: ``approveEngagementTimesheet`` (approve) and
  ``removeEngagementTimesheet`` (reject/send back — worker can resubmit).
- No ``editTimesheet`` mutation exists.
- Disputes are separate: ``addEngagementDispute`` and ``setEngagementDisputeApproval``.

## Attribute `ADD_ENGAGEMENT_DISPUTE`

## Attribute `APPROVE_ENGAGEMENT_TIMESHEET`

## Attribute `GET_TIMESHEET`

## Attribute `LIST_TIMESHEETS`

## Attribute `REMOVE_ENGAGEMENT_TIMESHEET`

## Attribute `SET_ENGAGEMENT_DISPUTE_APPROVAL`
