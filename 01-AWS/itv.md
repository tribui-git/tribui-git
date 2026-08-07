- Thiết kế hệ thống web scalable, high-availability trên AWS: vẽ kiến túc ALB -> ASG (multi-az) -> RDS Mutli-AZ, CloudFront + S3 (static file)

- Instance không SSH được, debug thế nào? : check Security group, check Network ACL, route table, key pair, instance status check

- Giảm chi phí AWS như thế nào? : dùng reserved/spot instance, S3 lifecycle, right-sizing, unused resources cleanup

- Troubleshooting DNS, Lambda timeout, S3 permission (403 thường gặp nhất)

- Câu chuyện dạng STAR (situation - task - action - result) về xử lý incident/outage, tối ưu chi phí, migrate hệ thống
