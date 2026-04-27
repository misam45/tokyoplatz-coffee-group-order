import React, { useMemo, useState } from "react";
import { Calendar, Check, ChevronDown, Clock, Coffee, CreditCard, Headphones, MapPin, Minus, PackageCheck, PenLine, Plus, Send, Truck } from "lucide-react";

const menuItems = [
  {
    id: "iced-americano",
    name: "아이스 카페 아메리카노",
    badge: "ICED ONLY",
    price: 470,
    unit: "円",
    defaultQty: 50,
    desc: "깔끔하고 산뜻한 TPC 시그니처 아이스 커피",
    image: "☕",
  },
  {
    id: "hot-latte",
    name: "카페 라떼",
    badge: "HOT ONLY",
    price: 520,
    unit: "円",
    defaultQty: 50,
    desc: "부드러운 우유 밸런스가 좋은 따뜻한 라떼",
    image: "🥛",
  },
  {
    id: "grapefruit-tea",
    name: "아이스 자몽 허니 블랙티",
    badge: "ICED ONLY",
    price: 590,
    unit: "円",
    defaultQty: 0,
    desc: "상큼한 자몽과 달콤한 허니 블랙티",
    image: "🍊",
  },
  {
    id: "yuzu-mint",
    name: "아이스 유자 민트 티",
    badge: "ICED ONLY",
    price: 610,
    unit: "円",
    defaultQty: 0,
    desc: "향긋한 유자와 민트의 청량한 조합",
    image: "🍋",
  },
];

const addOns = [
  { name: "하드 파이", qty: 10, price: 320 },
  { name: "미니 리프 파이", qty: 10, price: 390 },
  { name: "캡서버", qty: 3, price: 0, note: "무료 제공 · 반납 필요" },
  { name: "배송비", qty: 1, price: 5000, note: "100잔 이상 주문 시 무료 배송 검토" },
];

function formatJPY(value) {
  return new Intl.NumberFormat("ja-JP").format(value) + "円";
}

function SectionTitle({ eyebrow, title, desc }) {
  return (
    <div className="mb-8">
      {eyebrow && <p className="mb-2 text-sm font-semibold tracking-[0.2em] text-emerald-700">{eyebrow}</p>}
      <h2 className="text-2xl font-bold tracking-tight text-neutral-950 md:text-3xl">{title}</h2>
      {desc && <p className="mt-3 max-w-2xl text-sm leading-6 text-neutral-600 md:text-base">{desc}</p>}
    </div>
  );
}

function Field({ label, children, required = false, hint }) {
  return (
    <div className="grid border-t border-neutral-200 md:grid-cols-[220px_1fr]">
      <div className="bg-neutral-50 px-5 py-5 text-sm font-bold text-neutral-900 md:px-7">{label} {required && <span className="text-emerald-700">*</span>}</div>
      <div className="px-5 py-5 md:px-7">
        {children}
        {hint && <p className="mt-2 text-xs leading-5 text-neutral-500">{hint}</p>}
      </div>
    </div>
  );
}

function Input(props) {
  return <input {...props} className={`h-11 rounded-xl border border-neutral-200 bg-white px-4 text-sm outline-none transition focus:border-emerald-700 focus:ring-4 focus:ring-emerald-700/10 ${props.className || ""}`} />;
}

function Select({ children, className = "" }) {
  return (
    <div className={`relative inline-flex ${className}`}>
      <select className="h-11 min-w-48 appearance-none rounded-xl border border-neutral-200 bg-white px-4 pr-10 text-sm outline-none transition focus:border-emerald-700 focus:ring-4 focus:ring-emerald-700/10">
        {children}
      </select>
      <ChevronDown className="pointer-events-none absolute right-3 top-1/2 h-4 w-4 -translate-y-1/2 text-neutral-500" />
    </div>
  );
}

export default function TokyoPlatzGroupOrderPage() {
  const [customerType, setCustomerType] = useState("company");
  const [payment, setPayment] = useState("corporate-card");
  const [quantities, setQuantities] = useState(() => Object.fromEntries(menuItems.map((item) => [item.id, item.defaultQty])));

  const totalCups = useMemo(() => Object.values(quantities).reduce((sum, qty) => sum + qty, 0), [quantities]);
  const drinkTotal = useMemo(() => menuItems.reduce((sum, item) => sum + item.price * quantities[item.id], 0), [quantities]);
  const addOnTotal = addOns.reduce((sum, item) => sum + item.price * item.qty, 0);
  const total = drinkTotal + addOnTotal;

  const changeQty = (id, delta) => {
    setQuantities((prev) => ({ ...prev, [id]: Math.max(0, (prev[id] || 0) + delta) }));
  };

  return (
    <main className="min-h-screen bg-[#f7f5ef] text-neutral-950">
      <section className="relative overflow-hidden bg-[#123224] px-6 py-16 text-white md:px-10 md:py-24">
        <div className="absolute right-[-120px] top-[-120px] h-80 w-80 rounded-full bg-emerald-400/10 blur-3xl" />
        <div className="absolute bottom-[-140px] left-[-120px] h-96 w-96 rounded-full bg-white/10 blur-3xl" />
        <div className="mx-auto grid max-w-6xl gap-10 md:grid-cols-[1.15fr_0.85fr] md:items-end">
          <div>
            <p className="mb-4 text-sm font-semibold tracking-[0.25em] text-emerald-100">TOKYO PLATZ COFFEE</p>
            <h1 className="max-w-3xl text-4xl font-black tracking-tight md:text-6xl">Group Order</h1>
            <p className="mt-5 max-w-2xl text-base leading-7 text-white/78 md:text-lg">오피스, 행사, 미팅을 위한 커피 단체 주문 서비스입니다. 원하는 날짜와 시간에 맞춰 신선한 커피와 음료를 준비해드립니다.</p>
            <div className="mt-8 flex flex-wrap gap-3 text-sm">
              <span className="rounded-full bg-white px-4 py-2 font-semibold text-[#123224]">최소 50잔부터</span>
              <span className="rounded-full border border-white/25 px-4 py-2 text-white/85">4영업일 전 신청</span>
              <span className="rounded-full border border-white/25 px-4 py-2 text-white/85">담당자 확인 후 결제</span>
            </div>
          </div>
          <div className="rounded-[2rem] border border-white/10 bg-white/10 p-6 shadow-2xl backdrop-blur">
            <div className="flex items-center gap-4">
              <div className="flex h-16 w-16 items-center justify-center rounded-2xl bg-white text-3xl">☕</div>
              <div>
                <p className="text-sm text-white/60">Estimated Total</p>
                <p className="mt-1 text-3xl font-black">{formatJPY(total)}</p>
              </div>
            </div>
            <div className="mt-6 grid grid-cols-2 gap-3 text-sm">
              <div className="rounded-2xl bg-white/10 p-4"><p className="text-white/55">선택 음료 수량</p><p className="mt-1 text-2xl font-bold">{totalCups}잔</p></div>
              <div className="rounded-2xl bg-white/10 p-4"><p className="text-white/55">주문 상태</p><p className="mt-1 text-2xl font-bold">작성중</p></div>
            </div>
          </div>
        </div>
      </section>

      <section className="mx-auto max-w-6xl px-6 py-14 md:px-10">
        <SectionTitle title="구매 절차" desc="단체 주문은 신청 후 담당자 확인 및 상담을 거쳐 최종 결제가 진행됩니다." />
        <div className="grid gap-4 md:grid-cols-4">
          {[
            [PenLine, "Step 1", "단체 주문 신청", "배송 희망일 기준 최소 4영업일 전 신청해 주세요."],
            [Headphones, "Step 2", "접수 및 상담", "입력하신 정보로 주문 가능 여부와 일정을 확인합니다."],
            [CreditCard, "Step 3", "결제 진행", "견적 및 안내 내용에 따라 결제를 진행합니다."],
            [Truck, "Step 4", "배송 완료", "지정하신 시간에 맞춰 상품을 배송합니다."],
          ].map(([Icon, step, title, desc], idx) => (
            <div key={title} className="relative rounded-[1.7rem] border border-neutral-200 bg-white p-6 shadow-sm">
              {idx < 3 && <div className="absolute -right-3 top-1/2 z-10 hidden h-6 w-6 -translate-y-1/2 rotate-45 border-r-2 border-t-2 border-neutral-300 md:block" />}
              <div className="mb-6 flex h-20 w-20 items-center justify-center rounded-full bg-[#f1eee5] text-[#4a4037]"><Icon className="h-9 w-9" /></div>
              <p className="text-sm font-bold text-emerald-700">{step}</p>
              <h3 className="mt-1 font-black text-neutral-950">{title}</h3>
              <p className="mt-3 text-sm leading-6 text-neutral-600">{desc}</p>
            </div>
          ))}
        </div>
      </section>

      <section className="mx-auto max-w-6xl px-6 pb-14 md:px-10">
        <div className="grid gap-6 md:grid-cols-[0.8fr_1.2fr]">
          <div className="rounded-[2rem] bg-white p-7 shadow-sm">
            <h3 className="text-xl font-black">상담 안내</h3>
            <div className="mt-5 space-y-3 text-sm leading-6 text-neutral-700">
              <p>상담 및 운영 시간 : 평일 09:00 ~ 17:00</p>
              <p>점심시간 : 11:30 ~ 12:30</p>
              <p>토 / 일 / 공휴일 제외</p>
              <p>e-mail : delivery@tokyoplatzcoffee.jp</p>
            </div>
          </div>
          <div className="rounded-[2rem] bg-white p-7 shadow-sm">
            <h3 className="text-xl font-black">꼭 확인해 주세요.</h3>
            <ul className="mt-5 grid gap-2 text-sm leading-6 text-neutral-700 md:grid-cols-2">
              <li>· 최소 50잔부터 주문 가능합니다.</li>
              <li>· 배송 희망일 기준 최소 4영업일 전 신청해 주세요.</li>
              <li>· 일부 지역은 배송이 제한될 수 있습니다.</li>
              <li>· 결제 완료 후 주문 변경 및 취소가 제한될 수 있습니다.</li>
              <li>· 음료 특성상 단순 변심 환불은 어렵습니다.</li>
              <li>· 실제 상품은 이미지와 다를 수 있습니다.</li>
            </ul>
          </div>
        </div>
      </section>

      <section className="mx-auto max-w-6xl px-6 pb-14 md:px-10">
        <SectionTitle eyebrow="01" title="고객 정보를 입력해 주세요. (필수)" />
        <div className="overflow-hidden rounded-[1.7rem] border border-neutral-200 bg-white shadow-sm">
          <Field label="고객 유형" required>
            <div className="flex gap-5 text-sm">
              {["general", "company"].map((type) => (
                <label key={type} className="flex cursor-pointer items-center gap-2">
                  <input type="radio" checked={customerType === type} onChange={() => setCustomerType(type)} />
                  {type === "general" ? "일반" : "기업"}
                </label>
              ))}
            </div>
          </Field>
          <Field label="주문자명" required hint="특수문자 입력은 제한될 수 있습니다."><Input defaultValue="이소정" /></Field>
          <Field label="회사명" required={customerType === "company"}><Input placeholder="회사명을 입력해 주세요." /></Field>
          <Field label="결제 방법" required hint="카드 결제는 접수 후 등록된 번호로 결제 링크가 전송됩니다. 계좌이체는 담당자가 입금 계좌를 안내합니다.">
            <div className="flex flex-wrap gap-5 text-sm">
              {[
                ["personal-card", "신용/체크카드"],
                ["corporate-card", "기업 공용카드"],
                ["bank", "계좌이체"],
              ].map(([value, label]) => (
                <label key={value} className="flex cursor-pointer items-center gap-2">
                  <input type="radio" checked={payment === value} onChange={() => setPayment(value)} />
                  {label}
                </label>
              ))}
            </div>
          </Field>
          <Field label="전화번호" required hint="입력하신 번호로 상담 및 결제 링크가 발송됩니다.">
            <div className="flex flex-wrap gap-2"><Input className="w-24" defaultValue="010" /><Input className="w-28" defaultValue="4050" /><Input className="w-28" defaultValue="6955" /></div>
          </Field>
          <Field label="이메일" required><div className="flex flex-wrap items-center gap-2"><Input defaultValue="busan3059" /><span>@</span><Input defaultValue="naver.com" /><Select><option>직접입력</option><option>gmail.com</option><option>company.com</option></Select></div></Field>
        </div>
      </section>

      <section className="mx-auto max-w-6xl px-6 pb-14 md:px-10">
        <SectionTitle eyebrow="02" title="배송 정보를 입력해 주세요. (필수)" />
        <div className="overflow-hidden rounded-[1.7rem] border border-neutral-200 bg-white shadow-sm">
          <Field label="배송 희망 날짜" required hint="신청일로부터 영업일 기준 4일 이후부터 30일까지 신청 가능합니다."><div className="relative inline-flex"><Input type="date" className="w-72" /><Calendar className="pointer-events-none absolute right-4 top-1/2 h-4 w-4 -translate-y-1/2 text-neutral-500" /></div></Field>
          <Field label="배송 희망 시간" required hint="배송 가능 시간은 08:00 ~ 20:00입니다. 매장 및 지역별 가능 시간이 다를 수 있습니다."><Select><option>08:00 ~ 08:30</option><option>09:00 ~ 09:30</option><option>10:00 ~ 10:30</option><option>14:00 ~ 14:30</option></Select></Field>
          <Field label="캡서버 회수 시간" required hint="주문한 음료는 캡서버와 함께 제공되며, 입력하신 시간에 회수됩니다. 회수 불가 또는 시간 변경 시 추가 배송비가 발생할 수 있습니다."><div className="flex items-center gap-2"><Select className="min-w-24"><option>15</option><option>16</option><option>17</option></Select><span>:</span><Select className="min-w-24"><option>00</option><option>30</option></Select><button className="ml-2 h-11 rounded-xl bg-neutral-700 px-4 text-sm font-bold text-white">캡서버란?</button></div></Field>
          <Field label="배송지 주소" required hint="배송 지역에 따라 딜리버리 서비스가 불가하거나 추가 배송비가 발생할 수 있습니다.">
            <div className="grid gap-2 md:grid-cols-[180px_1fr]"><button className="h-11 rounded-xl bg-neutral-700 text-sm font-bold text-white">주소찾기</button><Input placeholder="기본 주소" /></div>
            <Input className="mt-2 w-full" placeholder="상세 주소를 입력해 주세요." />
          </Field>
        </div>
      </section>

      <section className="mx-auto max-w-6xl px-6 pb-14 md:px-10">
        <SectionTitle eyebrow="03" title="배달 받으실 상품을 선택해 주세요." desc="주문 가능한 음료는 아래 항목이며 50잔부터 주문 가능합니다. 아이스 음료는 캡서버 안에 얼음을 넣어 차갑게 제조하여 제공됩니다." />
        <div className="grid gap-5 md:grid-cols-4">
          {menuItems.map((item) => {
            const selected = quantities[item.id] > 0;
            return (
              <div key={item.id} className={`overflow-hidden rounded-[1.7rem] border bg-white shadow-sm transition ${selected ? "border-emerald-700" : "border-neutral-200"}`}>
                <div className="relative flex h-48 items-center justify-center bg-[#f1eee5] text-6xl">
                  <div className={`absolute left-5 top-5 flex h-9 w-9 items-center justify-center rounded-full ${selected ? "bg-emerald-700 text-white" : "bg-neutral-300 text-white"}`}><Check className="h-5 w-5" /></div>
                  <span className="absolute right-4 top-4 rounded-full border border-emerald-800 bg-white px-3 py-2 text-[11px] font-black text-emerald-800">{item.badge}</span>
                  {item.image}
                </div>
                <div className="p-5 text-center">
                  <h3 className="font-bold">{item.name}</h3>
                  <p className="mt-1 text-sm text-neutral-500">{formatJPY(item.price)}</p>
                  <p className="mt-3 min-h-10 text-xs leading-5 text-neutral-500">{item.desc}</p>
                </div>
                <div className="grid grid-cols-[56px_1fr_56px] border-t border-neutral-200">
                  <button onClick={() => changeQty(item.id, -1)} className="h-14 text-neutral-400 hover:bg-neutral-50"><Minus className="mx-auto h-4 w-4" /></button>
                  <div className="flex h-14 items-center justify-center border-x border-neutral-200 text-sm font-bold">{quantities[item.id]}</div>
                  <button onClick={() => changeQty(item.id, 1)} className="h-14 text-neutral-400 hover:bg-neutral-50"><Plus className="mx-auto h-4 w-4" /></button>
                </div>
              </div>
            );
          })}
        </div>
      </section>

      <section className="mx-auto max-w-6xl px-6 pb-20 md:px-10">
        <div className="grid gap-6 md:grid-cols-[1fr_380px]">
          <div className="rounded-[2rem] bg-white p-7 shadow-sm">
            <h2 className="text-2xl font-black">추가 요청사항</h2>
            <div className="mt-5 grid gap-4 md:grid-cols-2">
              <label className="flex items-center gap-3 rounded-2xl border border-neutral-200 p-4 text-sm"><input type="checkbox" /> 디카페인 변경 희망</label>
              <label className="flex items-center gap-3 rounded-2xl border border-neutral-200 p-4 text-sm"><input type="checkbox" /> 얼음 별도 제공 희망</label>
              <label className="flex items-center gap-3 rounded-2xl border border-neutral-200 p-4 text-sm"><input type="checkbox" defaultChecked /> 컵/슬리브/냅킨 포함</label>
              <label className="flex items-center gap-3 rounded-2xl border border-neutral-200 p-4 text-sm"><input type="checkbox" /> 별도 세금계산서 문의</label>
            </div>
            <textarea className="mt-4 h-32 w-full rounded-2xl border border-neutral-200 p-4 text-sm outline-none focus:border-emerald-700 focus:ring-4 focus:ring-emerald-700/10" placeholder="원두 변경, 배송 메모, 현장 담당자 연락처 등 필요한 요청사항을 입력해 주세요." />
          </div>

          <aside className="rounded-[2rem] bg-[#123224] p-7 text-white shadow-xl">
            <div className="mb-6 flex items-center gap-3"><PackageCheck className="h-6 w-6" /><h2 className="text-2xl font-black">최종 주문 정보</h2></div>
            <div className="space-y-3 text-sm">
              {menuItems.filter((item) => quantities[item.id] > 0).map((item) => (
                <div key={item.id} className="flex justify-between gap-4 text-white/82"><span>{item.name} × {quantities[item.id]}</span><strong className="text-white">{formatJPY(item.price * quantities[item.id])}</strong></div>
              ))}
              <div className="my-4 border-t border-white/15" />
              {addOns.map((item) => (
                <div key={item.name} className="flex justify-between gap-4 text-white/70"><span>{item.name} × {item.qty}<br /><em className="not-italic text-white/40">{item.note}</em></span><strong className="text-white">{item.price === 0 ? "무료" : formatJPY(item.price * item.qty)}</strong></div>
              ))}
            </div>
            <div className="my-6 border-t border-white/20" />
            <div className="flex items-end justify-between"><span className="text-white/65">결제 금액</span><strong className="text-3xl font-black">{formatJPY(total)}</strong></div>
            <button className="mt-7 flex h-14 w-full items-center justify-center gap-2 rounded-2xl bg-white font-black text-[#123224] transition hover:scale-[1.01]"><Send className="h-4 w-4" /> 단체 주문 신청하기</button>
            <p className="mt-4 text-center text-xs leading-5 text-white/45">신청 후 담당자가 주문 내용과 배송 가능 여부를 확인하여 연락드립니다.</p>
          </aside>
        </div>
      </section>
    </main>
  );
}
