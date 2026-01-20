## Logic Diagram

User {
  id:bigint
  email:string
  encrypted_password:string
  phone:string
  first_name:string
  last_name:string
  preferences:jsonb
  role:integer
  status:integer
  created_at:datetime
  updated_at:datetime
}

Contact {
  id:bigint
  user_id:bigint
  contact_id:bigint
  nickname:string
  status:integer
  created_at:datetime
  updated_at:datetime
}

Chat {
  id:bigint
  name:string
  type:string
  created_at:datetime
  updated_at:datetime
}

ChatMember {
  id:bigint
  user_id:bigint
  chat_id:bigint
  role:string
  status:integer
  created_at:datetime
  updated_at:datetime
}

Message {
  id:bigint
  content:text
  media:string
  timestamp:datetime
  user_id:bigint
  chat_id:bigint
  status:integer
  created_at:datetime
  updated_at:datetime
}
