## registry

```json
{
  "name": "demo1234",
  "username": "demo1234",
  "password": "1234qwer!@#$",
  "email": "1234@demo.com"
}
```

response:

```json
{
  "data": {
    "id": 1,
    "name": "demo1234",
    "username": "demo1234",
    "roles": [
      "USER"
    ],
    "email": "1234@demo.com",
    "isAccountDisabled": false,
    "createdAt": "2022-02-24T17:50:49.491Z",
    "updatedAt": "2022-02-24T17:50:49.491Z"
  },
  "meta": {}
}
```

## login

```json
{
  "username": "demo1234",
  "password": "1234qwer!@#$"
}
```

response

```json
{
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImRlbW8xMjM0Iiwic3ViIjoxLCJyb2xlcyI6WyJVU0VSIl0sImlhdCI6MTY0NTY5NjMzNiwiZXhwIjoxNjQ1Njk5OTM2fQ.kqLCLqixk8Nt6adGVm3fNnolBgr8NDSqOWZofeQoe0Ov4ZipIjVbVbCWe7XZpYlP6VXp4RyzQ-tUeVQTdMXYlvizg44IFExzAInJuQ-hmL7gPB09VF4lOQ4Qx6zeJtJ_-8D5YaQIVAjYa4l0_Rp45dbz4hEnkj-IXRMr75ScEJAUDpC2s_rEyMD1RBakgX0cuJ5ghFoRJo1AoW_LrmrDBzpJJogkGqlcx0rQsEbtPIjljQPT-Gz8M22dd1Hz1Q3c7UxPU_V2F6bMWuXxPzgPWwL4An1q3s5ZEQ91ggvKzhAdLBaHmb8EySCsYEfKJ67G08dpJF8Y4AbWuewDW9u5aw",
    "refreshToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOjEsImlhdCI6MTY0NTY5NjMzNiwiZXhwIjoxNjQ1NzAzNTM2fQ.bgY3AVk7lzslHorotVgzSW6T7wCU6KC90KHJNz2vZ-tql50Fd48vJZOhvYcuKuGo0CEnxMHaaQkaC0jeMgYNy73L_-pL5YhL1YK2DsFFG62j3WZLobNyUoAm6qT0aioSVqDfoipfeHWINzvOqvjWjSiaHrgWkazhx6vkFUrf0dgzINJOxotd6bIMJ9Pe8-E-TWf_gmUc75Wxx3CKIW9MlmcIgash5thJ7qzekh8iJKK-R10N7jIVXNvKfHmZiuQEkNV4Rbfjtcrl3BOcfOkGsbPSEP-kaGwzpIyIf8kIXGPiGMVvFBQz3LLj20sz3iQPxulQVj8TE6-OaLo2bdxfzw"
  },
  "meta": {}
}
```
