# Advanced Features and Security

## Permissions and Groups Setup

### Custom Permissions

We added the following custom permissions to the `Book` model in `models.py`:

- `can_view` → Allows viewing books
- `can_create` → Allows creating books
- `can_edit` → Allows editing books
- `can_delete` → Allows deleting books

### Groups

You can create groups in the Django Admin:

- **Viewers** → assign `can_view`
- **Editors** → assign `can_edit`, `can_create`
- **Admins** → assign all permissions

### Views

In `views.py`, we used `@permission_required` decorators to protect views:

- `book_list` → requires `can_view`
- `create_book` → requires `can_create`
- `edit_book` → requires `can_edit`
- `delete_book` → requires `can_delete`

### Testing

1. Create users in the Django admin.
2. Assign them to different groups.
3. Log in with those users and try accessing views to verify permissions.
