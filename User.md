Create user

create_user = client.create_user user: { email: 'email address', first_name: 'first name', last_name: 'last name', time_zone: "Pacific Time (US & Canada)" }

Get user info

get_user_info = client.get_user_info

Update user

update_user = client.update_user user: { email: 'new email address'}

Delete user

result = client.delete_user user: { id: 32523 }
