# Hỏi AI về pháp luật Việt Nam với Vilawist

Năm skill này hướng dẫn AI tra luật trên Vilawist ngay khi bạn hỏi, không dựa vào bản luật chép sẵn trong tệp.

> Tôi đang thử việc và muốn nghỉ. Tôi có phải báo trước cho công ty không?

[English](README.en.md)

## Bạn hỏi được gì

| Câu hỏi | Skill xử lý |
| --- | --- |
| Trong các văn bản về tiền lương tôi đang theo dõi, có thay đổi nào tôi chưa đọc? | [vilawist-monitor](skills/vilawist-monitor/SKILL.md) |
| Tôi đã trả nhà đúng hạn nhưng chủ nhà giữ tiền cọc. Tôi cần kiểm tra những gì để đòi lại cọc? | [vilawist-understand](skills/vilawist-understand/SKILL.md) |
| Tôi muốn đăng ký hộ kinh doanh ở Hà Nội. Tôi cần chuẩn bị giấy tờ gì và nộp ở đâu? | [vilawist-procedures](skills/vilawist-procedures/SKILL.md) |
| Tôi là bên thuê. Điều khoản tăng giá trong hợp đồng đính kèm có gì bất lợi cho tôi và nên sửa thế nào? | [vilawist-review](skills/vilawist-review/SKILL.md) |
| Quy định về thời gian thử việc vào ngày 2020-12-01 và ngày 2021-02-01 khác nhau thế nào? | [vilawist-research](skills/vilawist-research/SKILL.md) |

## Cài đặt

### Bước 1. Kết nối Vilawist (bắt buộc)

Mở [Kết nối AI trên Vilawist](https://vilawist.com/mcp) **(đang thử nghiệm)** và làm theo hướng dẫn cho ứng dụng đang dùng. Nếu ứng dụng hỏi địa chỉ máy chủ, nhập `https://vilawist.com/api/mcp`. Đăng nhập bằng tài khoản Google.

Với Claude Code và Codex, các lệnh ở bước 2 đã bao gồm phần kết nối và đăng nhập.

### Bước 2. Cài skill

Chỉ cần làm theo phần dành cho ứng dụng của bạn.

#### Claude trên web hoặc máy tính

1. Tải tệp ZIP của skill cần dùng: [Hiểu vấn đề pháp lý](https://vilawist.com/skills/vilawist-understand.zip), [Chọn phương án và thủ tục](https://vilawist.com/skills/vilawist-procedures.zip), [Nghiên cứu căn cứ](https://vilawist.com/skills/vilawist-research.zip), [Rà tài liệu](https://vilawist.com/skills/vilawist-review.zip), [Theo dõi thay đổi](https://vilawist.com/skills/vilawist-monitor.zip).
2. Vào **Settings > Capabilities** và bật **Code execution and file creation**.
3. Vào **Customize > Skills**, chọn **+** rồi **Create skill**. Chọn **Upload a skill** và tải tệp ZIP lên.

#### Claude Code

Nhập lần lượt hai lệnh sau trong Claude Code.

```text
/plugin marketplace add vilawist/vietnam-law-expert
/plugin install vietnam-law-expert@vietnam-law-expert
```

Plugin đã có sẵn cấu hình kết nối Vilawist (MCP). Gõ `/mcp` để đăng nhập.

#### Codex

Chép các thư mục bên trong `skills/` vào `~/.agents/skills`. Sau đó chạy lần lượt hai lệnh sau để kết nối và đăng nhập.

```sh
codex mcp add vilawist --url https://vilawist.com/api/mcp
codex mcp login vilawist
```

#### ChatGPT

Chỉ các gói Business, Enterprise, Healthcare và Edu cài được skill. Với các gói khác, hãy kết nối Vilawist ở bước 1 rồi dùng [câu lệnh mẫu](https://vilawist.com/mcp#kho-prompt).

## Giới hạn

AI có thể bỏ sót quy định hoặc dùng nhầm bản đã hết hiệu lực. Trước khi quyết định, hãy mở văn bản được dẫn và kiểm tra điều khoản áp dụng tại thời điểm xảy ra sự việc.

Nội dung để tham khảo, không thay cho tư vấn pháp lý. [Xem phạm vi sử dụng](DISCLAIMER.md).

## Báo sai

[Báo chỗ sai](https://github.com/vilawist/vietnam-law-expert/issues/new?template=bao-sai.yml) kèm câu đã hỏi, đoạn trả lời sai và đường dẫn đến văn bản đúng. Báo cáo sẽ hiển thị công khai. Hãy che thông tin cá nhân trước khi gửi.

[Đề xuất cải tiến](https://github.com/vilawist/vietnam-law-expert/issues/new?template=de-xuat.yml) · [Xem các thay đổi và đính chính](CHANGELOG.md)

## Giấy phép

Bộ skill được phát hành theo [giấy phép MIT](LICENSE).
