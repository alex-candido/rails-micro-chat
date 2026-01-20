## Concept Diagram

User {
  has_many :initiated_contacts, class_name: "Contact", foreign_key: "user_id", dependent: :destroy
  has_many :received_contacts, class_name: "Contact", foreign_key: "contact_id", dependent: :destroy
  has_many :sent_messages, class_name: "Message", foreign_key: "user_id", dependent: :destroy
  has_many :chat_members, dependent: :destroy
  has_many :chats, through: :chat_members
}

Contact {
  belongs_to :user
  belongs_to :contact_user, class_name: "User", foreign_key: "contact_id"
}

Chat {
  has_many :messages, dependent: :destroy
  has_many :chat_members, dependent: :destroy
  has_many :users, through: :chat_members
}

Message {
  belongs_to :user
  belongs_to :chat
}

ChatMember {
  belongs_to :user
  belongs_to :chat
}