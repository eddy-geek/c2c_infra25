Given this invoice for 1 month of Exoscale, with VMs running continuously:
*PRODUCT QUANTITY UNIT PRICE TOTAL (EUR EXC. VAT) Compute Running large VM (h) 1488.00000 0.09333000 138.88 Running medium VM (h) 8928.00000 0.04666000 416.58 Running micro VM (h) 5952.00000 0.00729000 43.39 Running small VM (h) 744.00000 0.02333000 17.36 Running tiny VM (h) 2976.00000 0.01458000 43.39 Volume (GB.h) 578831.99978 0.00014000 81.04 Elastic IP Address (h) 744.00000 0.01389000 10.33 Output network traffic (free tier) (GB) 3075.73459 0 0.00 Network related billing including private connect Network Load Balancer (h) 728.88498 0.03472000 25.31 Simple Object Storage Storage (GB.h) 1838811.95901 0.00002750 50.57*
make a comparison with the prices I would have on AWS in Europe. 
if you're missing some data on the workload, make some assumptions for a standard web app with HAproxy, PgSQL, Redis, Elastic, Python API backend, Image server. 
write down those assumptions.build a table with the results. 
you may want to make it an excel-like so that the computations are accurate

---

Here’s a like‑for‑like estimate of what your **Exoscale month** would cost on **AWS (EU/Paris – eu‑west‑3)**, assuming all VMs run 24×7 and mapping Exoscale sizes to the closest AWS instance sizes. I’ve also built an Excel workbook so you can adjust prices, FX, or assumptions and see the math update automatically.

**Download the workbook:** [Exoscale\_vs\_AWS\_cost\_comparison.xlsx](blob:https://m365.cloud.microsoft/2dc4b90e-6e31-4448-90f9-3a930a55db80)

***

## What I compared (and why)

*   **Region & pricing basis.** AWS prices are **on‑demand, Linux** in **EU (Paris)**. Where AWS lists prices in USD, I convert to EUR using **0.92 EUR/USD** (assumption—you can change this in the sheet). [\[fr-prod.as...rosoft.com\]](https://fr-prod.asyncgw.teams.microsoft.com/v1/objects/0-frca-d15-ada944f9aedd14c1f9f683b59e8af50b/views/original/Exoscale_vs_AWS_cost_comparison.xlsx)

*   **Compute mapping.** Exoscale’s “Standard” sizes map to vCPU/RAM as shown below; I picked the nearest AWS sizes with the same or closest vCPU/RAM. (I avoided burstable T‑family for continuously high‑CPU roles except where no exact non‑burstable match exists for very small RAM.) [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/), [\[exoscale.com\]](https://www.exoscale.com/pricing/)

    | Exoscale size | vCPU/RAM (Exoscale) | Count (from hours ÷ 744) | AWS size used  | vCPU/RAM |                                                                                                                                                                                          EU‑Paris price (USD/h) |
    | ------------- | ------------------: | -----------------------: | -------------- | -------: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
    | **Large**     |       4 vCPU / 8 GB |                        2 | **c7i.xlarge** |    4 / 8 |                      **$0.2121** [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/), [\[aws.amazon.com\]](https://aws.amazon.com/ec2/instance-types/c7i/) |
    | **Medium**    |       2 vCPU / 4 GB |                       12 | **c7i.large**  |    2 / 4 |                       **$0.1061** [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/c7i.xlarge) |
    | **Small**     |       2 vCPU / 2 GB |                        1 | **t3.small**†  |    2 / 2 |                        **$0.0236** [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/c7i.large) |
    | **Tiny**      |       1 vCPU / 1 GB |                        4 | **t3.micro**†  |    2 / 1 |                        **$0.0118** [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/t3.small) |
    | **Micro**     |     1 vCPU / 0.5 GB |                        8 | **t3.micro**†  |    2 / 1 | **$0.0118** (up‑sized from 0.5 GB) [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/t3.small) |

    †T‑family are **burstable** instances; for truly constant high CPU, you’d switch to C/M/R families, which would be costlier but avoid CPU credit throttling. [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/t3.micro)

*   **Block storage.** I treat Exoscale “Volume (GB·h)” as **EBS gp3** in Paris at **$0.0928/GB‑month** (Paris). (gp3 includes 3,000 IOPS & 125 MB/s baseline; I didn’t add extra IOPS/throughput). [\[docs.aws.amazon.com\]](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-type-specifications.html), [\[aws-pricing.com\]](https://aws-pricing.com/eu-west-3.html)

*   **Object storage.** I treat Exoscale “Simple Object Storage (GB·h)” as **S3 Standard** (\~**$0.0245/GB‑month** in EU). S3 Standard per‑region rates are on the AWS S3 pricing page; figure used here is representative for EU regions. [\[aws.amazon.com\]](https://aws.amazon.com/ebs/pricing/), [\[aws.amazon.com\]](https://aws.amazon.com/s3/pricing/)

*   **Elastic IP.** From Feb 1, 2024, **all public IPv4 (including EIP)** cost **$0.005 per IP‑hour**. Your invoice shows **744 h**, i.e., one IP for the month. [\[cloudzero.com\]](https://www.cloudzero.com/blog/s3-pricing/)

*   **Load balancer.** I model **1 Application Load Balancer** for 744 h and assume \~**1 LCU** average usage: **$0.0252/h + $0.008/LCU‑h** (rate varies slightly by region, this is a conservative reference). [\[aws.amazon.com\]](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/), [\[aws.amazon.com\]](https://aws.amazon.com/elasticloadbalancing/pricing/)

*   **Internet egress.** Exoscale line shows **3,075.73 GB** “free tier.” On AWS, the first **100 GB/mo are free** (account‑wide), then typical rate is **$0.09/GB** for the first 10 TB—so your billable is **\~2,975.73 GB**. (AWS also waives DTO if you move **off** AWS and request credits.) [\[cloudchipr.com\]](https://cloudchipr.com/blog/aws-load-balancer-pricing), [\[repost.aws\]](https://repost.aws/questions/QUwY2dJ9X8RdaHNRMfl3j-WA/data-transfer-pricing), [\[cloudoptimo.com\]](https://www.cloudoptimo.com/blog/understanding-aws-data-transfer-pricing/)

***

## Side‑by‑side cost comparison (1 month)

> **Result:** AWS estimate ≈ **€1,669.58** vs. Exoscale **€826.85** → AWS \~**2.0×** higher for this exact footprint (the big drivers are EC2 for the “medium/large” pool and Internet egress).  
> *(Workbook computes both USD and EUR; FX=0.92 used here.)*

| Line item                          | Exoscale € | AWS € (est) | Δ AWS–Exo € |
| ---------------------------------- | ---------: | ----------: | ----------: |
| Compute – **large** VMs (2×)       |     138.88 |      290.36 |     +151.48 |
| Compute – **medium** VMs (12×)     |     416.58 |      871.48 |     +454.90 |
| Compute – **micro** VMs (8×)       |      43.39 |       64.61 |      +21.22 |
| Compute – **small** VMs (1×)       |      17.36 |       16.15 |       −1.21 |
| Compute – **tiny** VMs (4×)        |      43.39 |       32.31 |      −11.08 |
| **Block storage** (gp3 equivalent) |      81.04 |       66.42 |      −14.62 |
| **Elastic IP** (1×)                |      10.33 |        3.42 |       −6.91 |
| **Data transfer out** (\~3.08 TB)  |       0.00 |      246.39 |     +246.39 |
| **Load balancer** (1×)             |      25.31 |       22.72 |       −2.59 |
| **Object storage** (S3 Std)        |      50.57 |       55.71 |       +5.14 |

**Notes on the table:**  
– Exoscale vCPU/RAM/price mapping uses Exoscale’s current “Standard” instance table. AWS sizes & prices are the Paris on‑demand rates shown above. EBS/S3 and network prices per the AWS pricing pages/blog posts. See the **Assumptions** sheet inside the Excel for all per‑hour/GB numbers and citations. [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/), [\[aws.amazon.com\]](https://aws.amazon.com/ec2/instance-types/c7i/), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/c7i.xlarge), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/c7i.large), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/t3.small), [\[docs.aws.amazon.com\]](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-type-specifications.html), [\[aws.amazon.com\]](https://aws.amazon.com/ebs/pricing/), [\[cloudzero.com\]](https://www.cloudzero.com/blog/s3-pricing/), [\[aws.amazon.com\]](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/), [\[aws.amazon.com\]](https://aws.amazon.com/elasticloadbalancing/pricing/), [\[cloudchipr.com\]](https://cloudchipr.com/blog/aws-load-balancer-pricing), [\[repost.aws\]](https://repost.aws/questions/QUwY2dJ9X8RdaHNRMfl3j-WA/data-transfer-pricing)

***

## How I derived the Exoscale footprint

Your invoice hours imply continuously‑running instances (744 h ≈ 31‑day month):

*   Large: **1,488 h → 2** instances
*   Medium: **8,928 h → 12** instances
*   Micro: **5,952 h → 8** instances
*   Small: **744 h → 1** instance
*   Tiny: **2,976 h → 4** instances  
    This matches Exoscale’s “Standard” sizes and unit prices list. [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/)

***

## Assumptions for your web stack (HAProxy, PgSQL, Redis, Elastic, Python API, Image server)

To remain close to your invoice while being realistic for a **standard web app**:

*   **Load balancing:** 1× ALB (L7) in front of 2× HAProxy VMs (from the “tiny/small” pool). 1 LCU average assumed for ALB. [\[aws.amazon.com\]](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/), [\[aws.amazon.com\]](https://aws.amazon.com/elasticloadbalancing/pricing/)
*   **API tier:** most of the **12× medium** VMs are Python API/worker nodes.
*   **Data tier:** **2×** of the larger pool for **Elasticsearch** data nodes; **1–2×** for **PostgreSQL** (EBS gp3 volumes; no extra PIOPS provisioned in this base calc). [\[aws-pricing.com\]](https://aws-pricing.com/eu-west-3.html)
*   **Caching & images:** Redis + image server on the remaining “medium/micro/tiny” nodes.
*   **Object storage:** Exoscale SOS ⇒ **S3 Standard**. [\[aws.amazon.com\]](https://aws.amazon.com/ebs/pricing/)
*   **Egress:** you served \~**3.08 TB** to the Internet; Exoscale treated it as within its free tier, while AWS charges after the first **100 GB**. [\[cloudchipr.com\]](https://cloudchipr.com/blog/aws-load-balancer-pricing)

> If any of these roles should be consolidated or moved to managed services (RDS for PostgreSQL, ElastiCache for Redis, OpenSearch Service), costs will shift—sometimes up, sometimes down (e.g., fewer EC2s but managed service charges).

***

## Where the gap comes from (and how to narrow it on AWS)

1.  **Compute family choice.** I used current‑gen x86 (**C7i**) for strict vCPU/RAM matching. If your stack is **ARM‑ready**, switching to **Graviton (C7g/M7g)** typically improves price/perf (often \~10–20% lower $/h), which could shave EC2 compute by low‑to‑mid teens. [\[exoscale.com\]](https://www.exoscale.com/pricing/), [\[aws.amazon.com\]](https://aws.amazon.com/blogs/aws/free-data-transfer-out-to-internet-when-moving-out-of-aws/)

2.  **Burstable vs non‑burstable.** I avoided T‑family for medium/large because you said *“running continuously.”* If actual CPU is light, you **could** move some mediums to **T3/T4g** (watch CPU credits), lowering EC2. [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/t3.micro)

3.  **Egress.** On Exoscale you paid **€0**; on AWS you only get **100 GB** free, then \~$0.09/GB. Putting **CloudFront** in front of S3/EC2 can cut regional egress and shift traffic into CloudFront’s **1 TB free** tier + lower edge rates. (Not priced here.) Also note AWS grants **free DTO** if you’re migrating **off** AWS (on request). [\[cloudchipr.com\]](https://cloudchipr.com/blog/aws-load-balancer-pricing), [\[cloudoptimo.com\]](https://www.cloudoptimo.com/blog/understanding-aws-data-transfer-pricing/)

4.  **Storage classes.** If your “image server” bucket is mostly rarely read, **S3 Intelligent‑Tiering / S3‑IA** will be cheaper than Standard; the Excel lets you swap the S3 rate. [\[aws.amazon.com\]](https://aws.amazon.com/ebs/pricing/)

5.  **Commitments.** **Savings Plans/Reserved Instances** for steady compute can reduce EC2 by 30–50% vs on‑demand (not applied here). [\[fr-prod.as...rosoft.com\]](https://fr-prod.asyncgw.teams.microsoft.com/v1/objects/0-frca-d15-ada944f9aedd14c1f9f683b59e8af50b/views/original/Exoscale_vs_AWS_cost_comparison.xlsx)

***

## A quick look at the totals

*   **Exoscale (from your invoice):** **€826.85** (excl. VAT)
*   **AWS estimate (on‑demand, EU‑Paris):** **$1,814.76 ≈ €1,669.58** (FX 0.92)  
    → **Δ ≈ +€842.7 / +102%**  
    *(Remove AWS Internet egress and the gap drops to \~€596.)*  
    (See the **Summary** sheet in the Excel.)

***

## Sources (key ones)

*   **Exoscale Standard instances (vCPU/RAM & €/h).** [\[aws.amazon.com\]](https://aws.amazon.com/ec2/pricing/on-demand/)
*   **EC2 on‑demand prices (EU‑Paris):** c7i.xlarge **$0.2121/h**, c7i.large **$0.1061/h**, t3.small **$0.0236/h**, t3.micro **$0.0118/h**. [\[aws.amazon.com\]](https://aws.amazon.com/ec2/instance-types/c7i/), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/c7i.xlarge), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/c7i.large), [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/t3.small)
*   **EBS gp3 (EU‑Paris): $0.0928/GB‑month.** [\[docs.aws.amazon.com\]](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-type-specifications.html)
*   **S3 pricing & storage classes (regional tables & concepts).** [\[aws.amazon.com\]](https://aws.amazon.com/ebs/pricing/)
*   **Elastic IP: $0.005/IP‑h from Feb 1, 2024**; **Data transfer out: 100 GB/mo free**, tiered thereafter; **DTO waiver if leaving AWS**. [\[cloudzero.com\]](https://www.cloudzero.com/blog/s3-pricing/), [\[cloudchipr.com\]](https://cloudchipr.com/blog/aws-load-balancer-pricing), [\[cloudoptimo.com\]](https://www.cloudoptimo.com/blog/understanding-aws-data-transfer-pricing/)
*   **ELB pricing model (ALB hourly + LCU).** [\[aws.amazon.com\]](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/), [\[aws.amazon.com\]](https://aws.amazon.com/elasticloadbalancing/pricing/)
*   **Instance families & guidance (burstable vs. general/compute).** [\[costcalc.c...optimo.com\]](https://costcalc.cloudoptimo.com/aws-pricing-calculator/ec2/t3.micro)

***

### Want me to re‑run this for a different region (e.g., **EU‑Ireland**), switch to **Graviton**, or model **Savings Plans**/**CloudFront**?

Or if you can share which roles each VM size covers (HAProxy/API/DB/Redis/Elastic/Images), I can tighten the mapping and update the spreadsheet automatically.
