# User Routes

## `/login`

Log In Page

### API Routes Used

- [`POST /api/auth/login`](./API-Documentation#log-in)

## `/signup`

Sign Up Page

### API Routes Used

- [`POST /api/auth/signup`](./API-Documentation#sign-up)

## `/`

Authentication not required to access

Navigation bar, search bar, list of groups, list of events

### API Routes Used

- [`GET /api/users/:id/groups`](./API-Documentation#retrieve-user-groups)
- [`GET /api/users/:id/events`](./API-Documentation#retrieve-user-events)

## `/groups/:id`

Navigation bar, details for specified group, group edit form, group
delete button

### API Routes Used

- [`GET /api/groups/:id`](./API-Documentation#retrieve-a-single-group)
- [`DELETE /api/groups/:id`](./API-Documentation#delete-a-group)
- [`PUT /api/groups/:id`](./API-Documentation#edit-a-group)

## `/create-group`

Navigation bar, Create Group form

### API Routes Used

- [`POST /api/groups/create]

## `/events/:id`

Navigation bar, details for specified event, Event Edit form, Event
Delete button, RSVP button, Comments Section, Add/Edit Comment Field

### API Routes Used

- [`GET /api/events/:id`](./API-Documentation#retrieve-a-single-event)
- [`DELETE /api/events/:id`](./API-Documentation#delete-an-event)
- [`PUT /api/events/:id`](./API-Documentation#edit-an-event)
- [`POST /api/events/:id/rsvps`](./API-Documentation#rsvp-for-an-event)
- [`DELETE /api/events/:id/rsvps`](./API-Documentation#remove-rsvp-for-an-event)
- [`POST /api/events/:id/comments`](./API-Documentation#comment-on-an-event)
- [`DELETE /api/events/:id/comments`](./API-Documentation#remove-comment-for-an-event)
- [`PUT /api/events/:id/comments`](./API-Documentation#edit-comment-for-an-event)

## `/create-event`

Navigation bar, Create Event form

### API Routes Used

- [`POST /api/groups/create]

