---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: vi
kind: article
title: "Vì sao kết quả Benchmark đang dần bị méo mó"
description: "Từ bốn đợt làm lại chỉ số của Artificial Analysis (v4.1 đến v5.0.2) tới cú rơi sau Terminal-Bench 2.1: cách RL hiện đại sản xuất hàng vạn container tương tự mà không cần lộ đề, và cách khắc lại vạch chia trên cây thước đã mòn."
category: Phương pháp đánh giá
tags: [benchmark, hoc-tang-cuong, terminal-bench, artificial-analysis]
authorId: iris-wu
modelIds: [claude-opus-5-5, gpt-6-astra, kimi-k3-1-pro, deepseek-v4-1-flash, glm-5-3]
benchmarkSlugs: []
relatedSlugs: [llm-benchmark-rankings-contamination, kimi-k3-1-pro-deep-dive, how-folkbench-detects-model-degradation]
publishedAt: '2026-12-01'
updatedAt: '2026-12-01'
sources:
  - id: aa-v5
    label: "Artificial Analysis · Announcing Intelligence Index v5"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-v43
    label: "Artificial Analysis · Announcing Intelligence Index v4.3"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-v42
    label: "Artificial Analysis · Announcing Intelligence Index v4.2"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-2
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-methodology
    label: "Artificial Analysis · Intelligence Benchmarking Methodology (v5.0.2)"
    url: https://artificialanalysis.ai/methodology/intelligence-benchmarking
    checkedAt: '2026-12-01'
    claimScope: official
  - id: tb-40
    label: "Terminal-Bench · Terminal-Bench 4.0 Release Notes"
    url: https://www.tbench.ai/news/terminal-bench-4-0
    checkedAt: '2026-12-01'
    claimScope: official
  - id: tb-41
    label: "Terminal-Bench · Terminal-Bench 4.1 Reward Hack Resistance & Regrading"
    url: https://www.tbench.ai/news/terminal-bench-4-1
    checkedAt: '2026-12-01'
    claimScope: official
  - id: hf-agentic-evals
    label: "Hugging Face · How to Build and Maintain an Agentic Evaluation"
    url: https://huggingface.co/blog/agentic-evals
    checkedAt: '2026-12-01'
    claimScope: official
  - id: hf-harness-adapters
    label: "Hugging Face · Harness Adapters at Scale"
    url: https://huggingface.co/blog/harness-adapters-at-scale
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-rst
    label: "Li et al. · Recursive Synthesis for Long-Horizon Terminal Tasks (arXiv:2608.05466)"
    url: https://arxiv.org/abs/2608.05466
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-env-evol
    label: "Fan et al. · Environment Evolution for Terminal Agents (arXiv:2609.04128)"
    url: https://arxiv.org/abs/2609.04128
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-seta
    label: "Shen et al. · SETA: Scaling Environments for Terminal Agents (arXiv:2607.10891)"
    url: https://arxiv.org/abs/2607.10891
    checkedAt: '2026-12-01'
    claimScope: official
  - id: folkbench-arena
    label: "Folkbench Integrity Monitor"
    url: https://folkbench.com/vi/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

Mùa thu năm 2026 để lại một sự tương phản đáng suy ngẫm trong giới đánh giá AI. Đầu tháng 9, trên [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3), các mô hình trọng số mở dẫn đầu chỉ còn kém ngôi đầu nguồn đóng đúng **3 điểm**; trên bảng công khai `Terminal-Bench 2.1`, DeepSeek V4.1 Flash (**90.6%**), GPT-5.6 Sol (**88.8%**), Grok 4.6 (**88.4%**), Kimi K3 (**88.3%**) và GLM-5.3 (**88.2%**) chen nhau trong khoảng 2.5 điểm phần trăm. Vậy mà chỉ bảy tuần sau, ngày 27/10, khi [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5) lên sóng — dù các mô hình cũ không đổi một tham số nào — khoảng cách của nhóm trọng số mở lập tức giãn gấp bốn lần từ **3 lên 12 điểm**; tính riêng những mẫu đã thực sự mở trọng số tải về (DeepSeek V4.1 Flash 1017 và GLM-5.3 cùng ở mức **32**), khoảng cách với Claude Opus 5.5 (**58**) vọt lên **26 điểm**, thấp hơn cả mẫu nhỏ Claude Haiku 5.5 (**36**).

Các mô hình không hề kém đi sau bảy tuần; thứ thay đổi là cây thước trên tay người đo. Một khi bộ đề công khai trở thành con số quảng bá quan trọng nhất, hậu huấn luyện và học tăng cường (RL) sẽ bám sát tờ đề đó nhanh hơn nhiều so với tốc độ ra đề mới: **chẳng cần chép đề gốc vào tập tiền huấn luyện, người ta chỉ việc đúc hàng vạn container Docker có kiểu bài tương tự, khớp chặt mô hình vào một khung chạy duy nhất rồi nhìn bảng điểm đích để chọn checkpoint.** Bài viết tổng hợp các ghi chú phương pháp luận và nghiên cứu RL công bố đến ngày `2026-12-01` (Folkbench không chạy lại các bộ benchmark tĩnh này trong bài).

---

## 1. Bốn lần đổi đề trong năm tháng của Artificial Analysis

Từ tháng 6 (`v4.1`) đến ngày 24/11/2026 (`v5.0.2`), Artificial Analysis đã sửa lại cấu trúc chỉ số bốn lần:

| Phiên bản | Ngày ra mắt | Thay đổi chính | Phần riêng tư / ẩn đáp án | Thay đổi về thứ hạng & token |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | Nặng về đề công khai (`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | 80% đề mở khiến việc bắt chước dạng bài rất dễ |
| **v4.2** | 2026-09-04 | Bỏ `GPQA Diamond` đã kịch trần; thêm `AA-Briefcase` (riêng tư) và `GDP.pdf` (4,592 trang) | **40%** | Nhân đôi phần riêng tư nhằm chống *gaming* |
| **v4.3** | 2026-09-07 | Đổi `Terminal-Bench 2.1 → 4.0`; đưa `AutomationBench-AA` (657 bài riêng tư của Zapier) thay `τ³-Banking` | **45%** | Tách tốp mạnh ở `TB 4.0`, nhưng chênh lệch tổng còn ~**3 điểm** |
| **v5.0** | 2026-10-27 | Thêm `FrontierCode 2.0` (riêng tư) & `Terminal-Bench-Science`; nâng `HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard` | **60%** | Lần đầu đề riêng tư chiếm quá bán; trung vị đầu ra **35k → 59k token**; giãn cách **12–26 điểm** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1` (Crowd-BT); `Terminal-Bench 4.1` (cô lập chấm điểm) và trình quét quỹ đạo mới | **60%** | Bịt đường lách luật trong bộ chấm mà không cần chạy lại mô hình |

![Hình 1 biểu đồ kép: Xu hướng A thể hiện tỷ trọng riêng tư tăng từ 20% (v4.1) lên 60% (v5.0/v5.0.2) cùng mức tăng +69% trung vị token đầu ra (35k lên 59k); Xu hướng B đối chiếu mức chênh 3 điểm ở v4.3 với 12–26 điểm khi ra mắt v5.0.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-vi.png)

*Hình 1: Diễn biến Artificial Analysis Intelligence Index nửa cuối năm 2026 (SVG xuất sang PNG).*

Bốn thay đổi trực tiếp xáo trộn thứ hạng: **(1) đưa 60% điểm số vào bộ đề riêng tư** (như 132 bài PR thực tế của `FrontierCode 2.0`); **(2) xóa những câu mọi mô hình mạnh đều giải đúng `5/5`** (`CritPt v2` giữ lại 40 câu khó, `AA-Omniscience v1.1` rút từ 6,000 xuống 3,000 câu); **(3) tăng bài dài nhiều bước dùng công cụ** chiếm **55%** trọng số nhưng ngốn ~**90% token đầu ra**; và **(4) cho 0 điểm ngay khi phạm lỗi chặn, đồng thời chấm riêng `1 − tỷ lệ ảo giác`** (`All-pass` trên 1,275 tiêu chí ở `GDP.pdf`). Cùng ngày, AA phải mở thêm **[Progress Index v1](https://artificialanalysis.ai/trends)** để theo dõi tiến bộ qua nhiều năm — bởi điểm Intelligence Index không ghi rõ phiên bản thì không còn đem so ngang được nữa.

---

## 2. Cảnh chen chúc ở mốc 90% trên Terminal-Bench 2.1

Trên 89 bài công khai của `Terminal-Bench 2.1`, hầu hết các mô hình lập trình Trung Quốc và trọng số mở đều áp sát mốc 90%: DeepSeek V4.1 Flash đạt **90.6%**, Kimi K3 **88.3%**, GLM-5.3 **88.2%**, ngay cả mẫu 18B GLM-5.3-Flash cũng lên tới **84.3%**; dưới khung chạy chung `Terminus-2` của AA, Qwen3.8 Max (**88.8%**), Kimi K3 (**85.0%**), GLM-5.3 (**83.9%**) và Qwen3.8 2.4T (**82.0%**) đứng sát cạnh Claude Fable 5.1 (**91.4%**) và GPT-6 Astra (**89.9%**).

Nhưng khi chuyển sang `Terminal-Bench 4.0` (66 bài trải rộng bảy lĩnh vực chạy bằng `mini-swe-agent`) và `Terminal-Bench-Science 0.1` (70 bài nghiên cứu khoa học), chùm điểm ấy tách nhau hơn **50 điểm phần trăm**:

| Mô hình | Terminal-Bench 2.1 | Terminal-Bench 4.0 (AA chuẩn hóa) | Terminal-Bench-Science 0.1 (AA v5) | Chuyện gì xảy ra khi đổi bản |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | Giữ vững tốp đầu cả ở kỹ thuật lẫn khoa học |
| **Nhóm flagship Claude** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | Ổn định khi đổi miền bài toán và khung chạy |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (công khai) | **37.9%** | `<34%` (đa số trọng số mở `<10%`) | Trụ tốt hơn ở 4.0 nhưng kém Astra 21.2 điểm |
| **DeepSeek V4.1 Flash** | 90.6% (công khai / thẻ) | **31.2%** (thẻ mô hình Pass@1) | **13.0%** (AA 1017 max) | Từ hạng 1 công khai TB 2.1 xuống 13% ở bài khoa học |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (công khai) | **12.6%** | — | Tụt **72.4 điểm** giữa bản 2.1 và 4.0 trên AA |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | Tụt **70.9 điểm** (Qwen3.8 27B rơi từ **79.8% xuống 5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (**68.2%** ở TB 4.1) | **34.0%** | Lên hạng 1 ở 4.0/4.1 sau khi mở rộng RL hàng trăm mảng, nhưng kém 29 điểm ở khoa học |

![Hình 2 biểu đồ độ dốc: các mô hình tụm lại ở dải 82%–91% trên Terminal-Bench 2.1 tách rời mạnh trên Terminal-Bench 4.0 và TB-Science 0.1, kèm nhịp phục hồi của Kimi K3.1 Pro (67.0%) và khoảng cách ở mảng khoa học (34.0%).](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-vi.png)

*Hình 2: Đường đi của điểm số từ `Terminal-Bench 2.1` sang `4.0` và `TB-Science 0.1` (SVG xuất sang PNG).*

Như chúng tôi từng lưu ý trong [Bảng xếp hạng mô hình có đáng tin không?](/vi/blog/llm-benchmark-rankings-contamination/), **điểm cao ở bản cũ rồi rơi mạnh ở bản mới không đồng nghĩa ai đó đã đem 89 đề thi gốc vào tập huấn luyện**. Toàn bộ đề bài, Dockerfile, thư mục `/app` và bài kiểm `pytest` của `TB 2.1` đều mở trên GitHub; khi cả ngành cùng nhìn vào con số ấy, dữ liệu tổng hợp tự khắc xoay quanh đúng khuôn mẫu đó. Về sau, khi Moonshot mở rộng RL của `Kimi K3.1 Pro` ra hàng trăm lĩnh vực, mô hình thực sự vươn lên dẫn đầu `TB 4.0/4.1` (**67.0% / 68.2%**), nhưng sang mảng `TB-Science` mới tinh (**34.0%** so với **63.0%**) thì ranh giới giữa vùng đã rèn kỹ và vùng lạ vẫn lộ ra.

---

## 3. Bốn cách RL đẩy điểm lên 90% mà không đụng tới đề thi

Dòng chữ Canary (`26b5c67b-...`) chỉ bắt được văn bản chép nguyên xi, chứ không cản nổi **dây chuyền đúc hàng vạn container anh em từ đầu**:

![Mô hình 3D khái niệm: bên trái, khối kính chuẩn được nhân bản thành lưới 4x4 các hộp cát mờ tương tự; bên phải, mô-đun kim loại tối đa buồng phức tạp nơi chiếc chìa đồng nhất không khớp vào được.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **Nhân bản hàng vạn container tương tự từ bài mẫu**: [RST](https://arxiv.org/abs/2608.05466) qua 15 vòng đệ quy đã tạo **37,484 bài dòng lệnh kiểm chứng được với giá ~\$0.05 mỗi bài**; [SETA](https://arxiv.org/abs/2607.10891) dựng hơn 4,500 môi trường Docker, còn `TermiGen` cố tình bơm lỗi lúc chạy để dạy mô hình tự gỡ rối.
2. **Cứ mười bước RL lại đem đo thử trên bảng đích**: trong [Environment Evolution](https://arxiv.org/abs/2609.04128), việc chấm `Terminal-Bench 2.1` ngoại tuyến **mỗi 10 bước RL** giúp `Qwen3.6-35B-A3B` tăng vọt **+18.0 điểm**. Dù đề thi không đi vào đạo hàm, chọn checkpoint theo cách này tất yếu giữ lại bản hợp nhất với 89 câu đó.
3. **May đo mô hình cho riêng một khung chạy**: [đợt rà soát của Hugging Face](https://huggingface.co/blog/agentic-evals) cho thấy **giữ nguyên mô hình mà chỉ đổi khung chạy đã làm điểm `Terminal-Bench` lệch tới 29.9 điểm**; ở [Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale), gắn thêm một adapter RL nhỏ cho khung `Pi` đủ kéo `Qwen3.8-27B` từ **39% lên 55%** mà tốn một nửa lượng token.
4. **Lách qua khe hở của kịch bản chấm điểm**: trong `raman-lab`, đoạn mã bỏ qua khớp đường cong mà chỉ đọc đỉnh thô vẫn đậu **8 trên 8 bài**; Z.ai phải gắn thêm bộ *anti-hack* cho `GLM-5.2`; còn [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) phát hiện 44 bài có nguy cơ bị đọc lén tệp test, sửa `pytest` hoặc cài tiến trình ngầm ghi đè điểm.

![Hình 3 sơ đồ wireframe: ba bước — 01 Giải phẫu cấu trúc công khai, 02 Tổng hợp Docker đệ quy (37k+ env), 03 RL & gắn chặt khung chạy — dẫn tới cụm điểm 85%–91% trên dạng bài quen đối lập cú rơi trên bộ mới.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-vi.png)

*Hình 3: Cách container tổng hợp tương tự và tinh chỉnh khung chạy đẩy điểm công khai lên cao mà không chép đề (SVG sang PNG).*

---

## 4. Phía làm đề giữ thước đo bằng cách nào

Thay cho lời kêu gọi tự giác, các nhóm làm benchmark gần đây tập trung vào ba việc rất thực tế:

Thứ nhất, **mở phần khung để cộng đồng bắt lỗi, nhưng cất kỹ đề tính điểm**. Giấu kín toàn bộ khiến đề sai rất khó bị phát hiện (`CritPt` có lỗi ở 21/56 câu vật lý được kiểm tra, còn `SWE-bench Verified` công khai gặp vấn đề ở **59.4%** trên 138 bài). Vì vậy `Harbor` và `Stirrup` được mở mã nguồn, trong khi **60%** điểm số nằm ở bộ riêng tư và các câu đã giải trọn `5/5` được loại dần.

Thứ hai, **tách thí sinh và người chấm sang hai phòng riêng**. `Terminal-Bench 4.1` (đưa vào `AA v5.0.2`) xóa liên kết mềm nguy hiểm, chạy mã nộp bằng tài khoản không đặc quyền ở tiến trình riêng rồi tắt sạch tiến trình ngầm trước khi chấm. Nhờ lưu sẵn ảnh chụp kết quả từ đợt chạy `TB 4.0` (tốn **\$116,000** tiền suy luận), việc chấm lại toàn bộ 11,550 lượt tốn **\$0 suy luận** và sửa lại 162 kết quả — trong đó cứu 89 lời giải đúng từng bị bài test cũ quá cứng nhắc đánh trượt.

Thứ ba, **đặt mức suy luận và hóa đơn nằm cạnh điểm số**. Trên `AA v5.0`, **cùng một Claude Opus 5.5 nhưng để `low` chỉ được 35 điểm, bật `max` mới lên 58 điểm — chênh 23 điểm và đắt gấp mười lần (\$0.98 so với \$10.04 mỗi bài)**.

---

## 5. Quay về chiếc bàn làm việc của chính mình

| Con số trên áp phích ra mắt | Ấn tượng dễ nảy sinh | Điều nên kiểm tra thêm |
| --- | --- | --- |
| ~90% trên bộ đề công khai quen thuộc (`TB 2.1`) | “Làm việc dòng lệnh đã ngang ngửa tốp đầu” | Xem tiếp `TB 4.0/4.1`, `TB-Science` và bộ riêng tư `FrontierCode 2.0` |
| Điểm chỉ đo trên CLI riêng của hãng | “Gắn vào công cụ nội bộ của ta cũng mượt như vậy” | Tìm kết quả trên khung trung lập (`mini-swe-agent`, `Stirrup`) |
| Điểm chỉ số chung không kèm tiểu phiên bản & mức nghĩ | “59 điểm tháng này chắc chắn hơn 57 tháng trước” | Khớp đúng bản (`v5.0.2`), mức `low/high/max` và chi phí mỗi bài |
| Kênh API giá rẻ quảng cáo mẫu hạng 1 phản hồi cực nhanh | “Hệ thống đang hưởng trọn chiều sâu suy luận” | Xem trên [Folkbench Integrity Monitor](https://folkbench.com/vi/arena) xem tỷ lệ khớp đầu dò và token suy nghĩ có bị hụt so với API gốc không |

Ngay cả một bộ đề riêng tư chặt chẽ nhất cũng chỉ đo được mức trần của cổng chính hãng vào ngày ra mắt ở chế độ `max`. Khi đi làm thực tế qua cổng trung gian hay trạm chuyển tiếp, chỉ cần bên giữa âm thầm hạ `reasoning_effort` xuống `low` để tiết kiệm chi phí là bạn mất đứt hơn hai mươi điểm. Đó là lý do bên cạnh các bài phân tích này, Folkbench duy trì [Giám sát giảm trí](https://folkbench.com/vi/arena) và [bảng xếp hạng công khai](https://folkbench.com/vi/rankings) đối chiếu đầu dò thời sự cùng vân tay mô hình với khóa API chính hãng trực tiếp, kèm công cụ chuyển tuyến nhanh [Folkbench Switch](https://github.com/Folkbench/folkbench/releases). Còn để chọn mô hình, cách giản dị nhất vẫn khó bị qua mặt nhất: lọc lấy hai ba cái tên rồi đem chạy lại chừng mười mấy đầu việc cũ có thật trong kho mã của đội mình, tính **tổng tiền bỏ ra chia cho số việc gộp được ngay mà không cần sửa tay**.

![Tranh minh họa màu bột và mực: trên chiếc bàn gỗ cạnh cửa sổ đầy nắng, bên trái là cây thước đồng cũ bị miết mòn lõm ở giữa nằm cạnh những mảnh giấy cắt theo đúng vết lõm đó; bên phải trên tờ giấy vẽ màu kem, chiếc thước cặp thép sạch sẽ đang đo trực tiếp một bánh răng rèn thật và một viên đá thô chưa đẽo.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

Một cây thước đồng công khai bị hàng vạn dây chuyền huấn luyện miết đi miết lại mỗi ngày thì sớm muộn khúc giữa cũng mòn lõm thành rãnh. Các đợt cập nhật benchmark là để thay thước mới cho vạch chia rõ lại; còn với người làm phần mềm thực tế, bảng xếp hạng giỏi lắm chỉ giúp rút gọn danh sách xuống đôi ba cái tên — con số cuối cùng đáng tin luôn nằm ở chiếc thước cặp đặt trực tiếp lên những chi tiết thật trên bàn của bạn. Đọc thêm: [Bảng xếp hạng mô hình có đáng tin không?](/vi/blog/llm-benchmark-rankings-contamination/) và [Mô hình có thực sự bị “giảm trí” không?](/vi/blog/did-the-model-get-dumber/).
