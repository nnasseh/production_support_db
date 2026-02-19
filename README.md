# production_support_db
#Production Incident Investigation Database
# 3 collection here 
{
  "_id": "U1001",
  "fullName": "Sarah Chen",
  "email": "sarah.chen@company.com",
  "status": "ACTIVE",
  "createdDate": "2025-11-01T10:15:30Z",
  "lastLogin": "2026-02-19T08:22:11Z",
  "roles": ["USER"],
  "failedLoginAttempts": 0
}
{
  "_id": "L9001",
  "userId": "U1001",
  "timestamp": "2026-02-19T08:22:11Z",
  "ipAddress": "192.168.1.10",
  "status": "SUCCESS",
  "failureReason": null
}
{
  "_id": "T5001",
  "userId": "U1001",
  "amount": 2500,
  "currency": "CAD",
  "status": "FAILED",
  "failureReason": "INSUFFICIENT_FUNDS",
  "timestamp": "2026-02-19T09:01:22Z"
}
# investigate in production example 
db.login_audit.find({
  userId: "U1001",
  status: "FAILED"
})

db.users.find({
  _id: "U1001"
})
db.transactions.find({
  status: "FAILED"
})
db.transactions.aggregate([
 {
   $match: { status: "FAILED" }
 },
 {
   $group: {
     _id: "$userId",
     totalFailed: { $sum: 1 }
   }
 }
])
