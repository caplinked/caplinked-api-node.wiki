Get organization info

get_organization_info = client.get_organization_info

Update organization info

update_organization_info = client.update_organization_info name: 'name', description: 'description', location: 'location', billing_email: 'billing email address', url: 'url'

Update organization support info

update_organization_support_info = client.update_organization_support_info email: 'support email', phone_number: 'support phone number', website: 'support website'

Add organization member

add_organization_member = client.add_organization_member user_id: user[:id]

remove organization member

remove_organization_member = client.remove_organization_member user_id: 101

show organization members

show_organization_members = client.show_organization_members
