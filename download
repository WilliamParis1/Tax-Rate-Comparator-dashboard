import { useState, useCallback } from "react";
import {
  BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend,
  ResponsiveContainer, ScatterChart, Scatter, Cell, ReferenceLine,
  RadarChart, PolarGrid, PolarAngleAxis, PolarRadiusAxis, Radar,
  ComposedChart, Area, Line
} from "recharts";

const INITIAL_DATA = [
  { country: "UAE", code: "AE", region: "Middle East", incomeTax: 0, capitalGains: 0, color: "#00C9A7" },
  { country: "Saudi Arabia", code: "SA", region: "Middle East", incomeTax: 0, capitalGains: 0, color: "#00B4D8" },
  { country: "Bahrain", code: "BH", region: "Middle East", incomeTax: 0, capitalGains: 0, color: "#0096C7" },
  { country: "Qatar", code: "QA", region: "Middle East", incomeTax: 0, capitalGains: 0, color: "#48CAE4" },
  { country: "Singapore", code: "SG", region: "Asia", incomeTax: 22, capitalGains: 0, color: "#CAF0F8" },
  { country: "Hong Kong", code: "HK", region: "Asia", incomeTax: 15, capitalGains: 0, color: "#ADE8F4" },
  { country: "Switzerland", code: "CH", region: "Europe", incomeTax: 40, capitalGains: 0, color: "#90E0EF" },
  { country: "Monaco", code: "MC", region: "Europe", incomeTax: 0, capitalGains: 0, color: "#0077B6" },
  { country: "United States", code: "US", region: "Americas", incomeTax: 37, capitalGains: 20, color: "#FF6B6B" },
  { country: "United Kingdom", code: "GB", region: "Europe", incomeTax: 45, capitalGains: 24, color: "#EE6C4D" },
  { country: "France", code: "FR", region: "Europe", incomeTax: 45, capitalGains: 30, color: "#E76F51" },
  { country: "Germany", code: "DE", region: "Europe", incomeTax: 45, capitalGains: 26.375, color: "#F4A261" },
  { country: "Japan", code: "JP", region: "Asia", incomeTax: 45, capitalGains: 20.315, color: "#E9C46A" },
  { country: "Australia", code: "AU", region: "Oceania", incomeTax: 45, capitalGains: 22.5, color: "#FFBE0B" },
  { country: "Canada", code: "CA", region: "Americas", incomeTax: 33, capitalGains: 16.5, color: "#FB5607" },
  { country: "Ireland", code: "IE", region: "Europe", incomeTax: 40, capitalGains: 33, color: "#FF006E" },
  { country: "Netherlands", code: "NL", region: "Europe", incomeTax: 49.5, capitalGains: 36, color: "#8338EC" },
  { country: "Sweden", code: "SE", region: "Europe", incomeTax: 52.3, capitalGains: 30, color: "#3A86FF" },
  { country: "Denmark", code: "DK", region: "Europe", incomeTax: 55.9, capitalGains: 42, color: "#7209B7" },
  { country: "Norway", code: "NO", region: "Europe", incomeTax: 47.4, capitalGains: 37.84, color: "#560BAD" },
  { country: "Portugal", code: "PT", region: "Europe", incomeTax: 48, capitalGains: 28, color: "#480CA8" },
  { country: "South Korea", code: "KR", region: "Asia", incomeTax: 45, capitalGains: 22, color: "#B5179E" },
  { country: "Israel", code: "IL", region: "Middle East", incomeTax: 50, capitalGains: 25, color: "#F72585" },
  { country: "India", code: "IN", region: "Asia", incomeTax: 42.74, capitalGains: 20, color: "#E63946" },
  { country: "Brazil", code: "BR", region: "Americas", incomeTax: 27.5, capitalGains: 15, color: "#457B9D" },
  { country: "Mexico", code: "MX", region: "Americas", incomeTax: 35, capitalGains: 10, color: "#1D3557" },
];

const REGION_COLORS = {
  "Middle East": "#00C9A7",
  "Asia": "#3A86FF",
  "Europe": "#8338EC",
  "Americas": "#FF6B6B",
  "Oceania": "#FFBE0B",
};

const tabs = ["Overview", "Scatter Plot", "Regional", "Savings Calculator"];

const CustomTooltip = ({ active, payload, label }) => {
  if (!active || !payload?.length) return null;
  return (
    <div style={{
      background: "rgba(15, 15, 25, 0.95)",
      border: "1px solid rgba(255,255,255,0.1)",
      borderRadius: 8,
      padding: "12px 16px",
      backdropFilter: "blur(10px)",
      fontSize: 13,
    }}>
      <p style={{ color: "#fff", fontWeight: 700, marginBottom: 6 }}>{label || payload[0]?.payload?.country}</p>
      {payload.map((p, i) => (
        <p key={i} style={{ color: p.color || p.fill, margin: "3px 0" }}>
          {p.name}: <strong>{typeof p.value === "number" ? p.value.toFixed(1) : p.value}%</strong>
        </p>
      ))}
    </div>
  );
};

export default function TaxDashboard() {
  const [data, setData] = useState(INITIAL_DATA);
  const [activeTab, setActiveTab] = useState(0);
  const [loading, setLoading] = useState(false);
  const [lastUpdated, setLastUpdated] = useState(null);
  const [updateLog, setUpdateLog] = useState([]);
  const [salary, setSalary] = useState(500000);
  const [gains, setGains] = useState(200000);
  const [sortBy, setSortBy] = useState("incomeTax");
  const [highlightUAE, setHighlightUAE] = useState(true);
  const [selectedRegions, setSelectedRegions] = useState(Object.keys(REGION_COLORS));

  const filteredData = data.filter(d => selectedRegions.includes(d.region));
  const sortedData = [...filteredData].sort((a, b) => a[sortBy] - b[sortBy]);

  const fetchUpdatedRates = useCallback(async () => {
    setLoading(true);
    setUpdateLog(prev => [...prev, { time: new Date(), msg: "Searching for latest tax rates..." }]);
    try {
      const countries = data.map(d => d.country).join(", ");
      const response = await fetch("/api/anthropic", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          tools: [{ type: "web_search_20250305", name: "web_search" }],
          messages: [{
            role: "user",
            content: `You are a tax data assistant. Search for the CURRENT top marginal personal income tax rate and capital gains tax rate for these countries: ${countries}.

Return ONLY a JSON array (no markdown, no backticks, no explanation) with objects like:
[{"country":"UAE","incomeTax":0,"capitalGains":0}, ...]

Use the top marginal rate for income tax. For capital gains, use the rate for long-term gains on listed securities where applicable. If a country has no tax, use 0.`
          }]
        })
      });

      if (!response.ok) {
        const errText = await response.text();
        throw new Error(`Server responded ${response.status}: ${errText}`);
      }

      const result = await response.json();
      const textContent = result.content?.filter(b => b.type === "text").map(b => b.text).join("");
      if (textContent) {
        const clean = textContent.replace(/```json|```/g, "").trim();
        const parsed = JSON.parse(clean);
        if (Array.isArray(parsed)) {
          setData(prev => prev.map(item => {
            const updated = parsed.find(p =>
              p.country?.toLowerCase() === item.country.toLowerCase()
            );
            if (updated) {
              return {
                ...item,
                incomeTax: typeof updated.incomeTax === "number" ? updated.incomeTax : item.incomeTax,
                capitalGains: typeof updated.capitalGains === "number" ? updated.capitalGains : item.capitalGains,
              };
            }
            return item;
          }));
          setLastUpdated(new Date());
          setUpdateLog(prev => [...prev, { time: new Date(), msg: `Updated ${parsed.length} countries successfully.` }]);
        }
      }
    } catch (err) {
      setUpdateLog(prev => [...prev, { time: new Date(), msg: `Error: ${err.message}` }]);
    }
    setLoading(false);
  }, [data]);

  const calcSavings = (country) => {
    const incomeTaxPaid = salary * (country.incomeTax / 100);
    const gainsTaxPaid = gains * (country.capitalGains / 100);
    const totalTax = incomeTaxPaid + gainsTaxPaid;
    return { incomeTaxPaid, gainsTaxPaid, totalTax };
  };

  const savingsData = sortedData.map(d => {
    const { totalTax } = calcSavings(d);
    return { ...d, totalTax, netIncome: salary + gains - totalTax };
  }).sort((a, b) => a.totalTax - b.totalTax);

  const avgIncome = (filteredData.reduce((s, d) => s + d.incomeTax, 0) / filteredData.length).toFixed(1);
  const avgGains = (filteredData.reduce((s, d) => s + d.capitalGains, 0) / filteredData.length).toFixed(1);
  const zeroTaxCount = filteredData.filter(d => d.incomeTax === 0 && d.capitalGains === 0).length;

  const regionData = Object.keys(REGION_COLORS).filter(r => selectedRegions.includes(r)).map(region => {
    const countries = data.filter(d => d.region === region);
    return {
      region,
      avgIncome: +(countries.reduce((s, d) => s + d.incomeTax, 0) / countries.length).toFixed(1),
      avgGains: +(countries.reduce((s, d) => s + d.capitalGains, 0) / countries.length).toFixed(1),
      count: countries.length,
    };
  });

  return (
    <div style={{
      fontFamily: "'DM Sans', 'Helvetica Neue', sans-serif",
      background: "linear-gradient(165deg, #0a0a1a 0%, #0f0f2e 40%, #0a0a1a 100%)",
      color: "#e0e0f0",
      minHeight: "100vh",
      padding: 0,
    }}>
      <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet" />

      {/* Header */}
      <div style={{
        padding: "32px 32px 0",
        borderBottom: "1px solid rgba(255,255,255,0.05)",
        paddingBottom: 24,
      }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", flexWrap: "wrap", gap: 16 }}>
          <div>
            <div style={{ display: "flex", alignItems: "center", gap: 12, marginBottom: 8 }}>
              <div style={{
                width: 10, height: 10, borderRadius: "50%",
                background: "#00C9A7", boxShadow: "0 0 12px #00C9A7",
              }} />
              <span style={{ fontFamily: "'Space Mono', monospace", fontSize: 11, color: "#00C9A7", letterSpacing: 3, textTransform: "uppercase" }}>
                Global Tax Intelligence
              </span>
            </div>
            <h1 style={{
              fontSize: 28, fontWeight: 700, margin: 0,
              background: "linear-gradient(135deg, #fff 0%, #a0a0c0 100%)",
              WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent",
            }}>
              Tax Rate Comparator
            </h1>
            <p style={{ fontSize: 13, color: "#6a6a8a", marginTop: 6 }}>
              Personal Income & Capital Gains — {data.length} Countries
            </p>
          </div>

          <div style={{ display: "flex", gap: 12, alignItems: "center", flexWrap: "wrap" }}>
            <button
              onClick={fetchUpdatedRates}
              disabled={loading}
              style={{
                background: loading ? "rgba(0,201,167,0.15)" : "linear-gradient(135deg, #00C9A7, #00B4D8)",
                color: loading ? "#00C9A7" : "#000",
                border: "none", borderRadius: 8,
                padding: "10px 20px", fontSize: 13, fontWeight: 700,
                cursor: loading ? "wait" : "pointer",
                fontFamily: "'Space Mono', monospace",
                transition: "all 0.2s",
              }}
            >
              {loading ? "⟳ Fetching..." : "⟳ AI Update Rates"}
            </button>
            {lastUpdated && (
              <span style={{ fontSize: 11, color: "#6a6a8a", fontFamily: "'Space Mono', monospace" }}>
                Last: {lastUpdated.toLocaleTimeString()}
              </span>
            )}
          </div>
        </div>

        {/* Stat cards */}
        <div style={{ display: "flex", gap: 16, marginTop: 24, flexWrap: "wrap" }}>
          {[
            { label: "Avg. Income Tax", value: `${avgIncome}%`, accent: "#FF6B6B" },
            { label: "Avg. Capital Gains", value: `${avgGains}%`, accent: "#8338EC" },
            { label: "Zero-Tax Nations", value: zeroTaxCount, accent: "#00C9A7" },
            { label: "UAE Advantage", value: "0% / 0%", accent: "#FFBE0B" },
          ].map((s, i) => (
            <div key={i} style={{
              flex: "1 1 140px",
              background: "rgba(255,255,255,0.03)",
              border: "1px solid rgba(255,255,255,0.06)",
              borderRadius: 10, padding: "14px 18px",
            }}>
              <div style={{ fontSize: 11, color: "#6a6a8a", fontFamily: "'Space Mono', monospace", letterSpacing: 1, textTransform: "uppercase" }}>{s.label}</div>
              <div style={{ fontSize: 22, fontWeight: 700, color: s.accent, marginTop: 4 }}>{s.value}</div>
            </div>
          ))}
        </div>

        {/* Tabs */}
        <div style={{ display: "flex", gap: 0, marginTop: 24 }}>
          {tabs.map((t, i) => (
            <button key={t} onClick={() => setActiveTab(i)} style={{
              background: activeTab === i ? "rgba(255,255,255,0.08)" : "transparent",
              border: "none",
              borderBottom: activeTab === i ? "2px solid #00C9A7" : "2px solid transparent",
              color: activeTab === i ? "#fff" : "#6a6a8a",
              padding: "10px 20px", fontSize: 13, fontWeight: 600,
              cursor: "pointer", transition: "all 0.2s",
              fontFamily: "'DM Sans', sans-serif",
            }}>
              {t}
            </button>
          ))}
        </div>
      </div>

      {/* Filters row */}
      <div style={{ padding: "16px 32px", display: "flex", gap: 16, alignItems: "center", flexWrap: "wrap" }}>
        <div style={{ display: "flex", gap: 8, alignItems: "center" }}>
          <span style={{ fontSize: 11, color: "#6a6a8a", fontFamily: "'Space Mono', monospace" }}>REGIONS:</span>
          {Object.entries(REGION_COLORS).map(([r, c]) => (
            <button key={r} onClick={() => {
              setSelectedRegions(prev =>
                prev.includes(r) ? prev.filter(x => x !== r) : [...prev, r]
              );
            }} style={{
              background: selectedRegions.includes(r) ? c + "22" : "transparent",
              border: `1px solid ${selectedRegions.includes(r) ? c : "rgba(255,255,255,0.1)"}`,
              borderRadius: 20, padding: "4px 12px",
              color: selectedRegions.includes(r) ? c : "#6a6a8a",
              fontSize: 11, cursor: "pointer", fontWeight: 600,
              transition: "all 0.2s",
            }}>
              {r}
            </button>
          ))}
        </div>
        <label style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 12, color: "#6a6a8a", cursor: "pointer", marginLeft: "auto" }}>
          <input type="checkbox" checked={highlightUAE} onChange={e => setHighlightUAE(e.target.checked)}
            style={{ accentColor: "#00C9A7" }} />
          Highlight UAE
        </label>
      </div>

      {/* Chart area */}
      <div style={{ padding: "0 32px 32px" }}>

        {/* Tab 0: Overview bar chart */}
        {activeTab === 0 && (
          <div>
            <div style={{ display: "flex", gap: 10, marginBottom: 16 }}>
              <button onClick={() => setSortBy("incomeTax")} style={{
                background: sortBy === "incomeTax" ? "rgba(255,107,107,0.15)" : "rgba(255,255,255,0.03)",
                border: `1px solid ${sortBy === "incomeTax" ? "#FF6B6B" : "rgba(255,255,255,0.08)"}`,
                color: sortBy === "incomeTax" ? "#FF6B6B" : "#6a6a8a",
                borderRadius: 6, padding: "6px 14px", fontSize: 12, cursor: "pointer", fontWeight: 600,
              }}>
                Sort by Income Tax
              </button>
              <button onClick={() => setSortBy("capitalGains")} style={{
                background: sortBy === "capitalGains" ? "rgba(131,56,236,0.15)" : "rgba(255,255,255,0.03)",
                border: `1px solid ${sortBy === "capitalGains" ? "#8338EC" : "rgba(255,255,255,0.08)"}`,
                color: sortBy === "capitalGains" ? "#8338EC" : "#6a6a8a",
                borderRadius: 6, padding: "6px 14px", fontSize: 12, cursor: "pointer", fontWeight: 600,
              }}>
                Sort by Capital Gains
              </button>
            </div>
            <div style={{
              background: "rgba(255,255,255,0.02)",
              border: "1px solid rgba(255,255,255,0.05)",
              borderRadius: 12, padding: 20,
            }}>
              <ResponsiveContainer width="100%" height={500}>
                <BarChart data={sortedData} margin={{ top: 10, right: 20, left: 0, bottom: 80 }}>
                  <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.04)" />
                  <XAxis dataKey="country" angle={-45} textAnchor="end" tick={{ fill: "#6a6a8a", fontSize: 11 }} interval={0} height={80} />
                  <YAxis tick={{ fill: "#6a6a8a", fontSize: 11 }} domain={[0, 60]} tickFormatter={v => `${v}%`} />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend wrapperStyle={{ paddingTop: 10, fontSize: 12 }} />
                  <Bar dataKey="incomeTax" name="Income Tax %" fill="#FF6B6B" radius={[4, 4, 0, 0]} opacity={0.85}>
                    {sortedData.map((d, i) => (
                      <Cell
                        key={i}
                        fill={highlightUAE && d.country === "UAE" ? "#00C9A7" : "#FF6B6B"}
                        stroke={highlightUAE && d.country === "UAE" ? "#00C9A7" : "none"}
                        strokeWidth={highlightUAE && d.country === "UAE" ? 2 : 0}
                      />
                    ))}
                  </Bar>
                  <Bar dataKey="capitalGains" name="Capital Gains %" fill="#8338EC" radius={[4, 4, 0, 0]} opacity={0.85}>
                    {sortedData.map((d, i) => (
                      <Cell
                        key={i}
                        fill={highlightUAE && d.country === "UAE" ? "#00C9A7" : "#8338EC"}
                      />
                    ))}
                  </Bar>
                </BarChart>
              </ResponsiveContainer>
            </div>
          </div>
        )}

        {/* Tab 1: Scatter Plot */}
        {activeTab === 1 && (
          <div style={{
            background: "rgba(255,255,255,0.02)",
            border: "1px solid rgba(255,255,255,0.05)",
            borderRadius: 12, padding: 20,
          }}>
            <p style={{ fontSize: 12, color: "#6a6a8a", marginBottom: 12 }}>
              Each dot is a country. Bottom-left = lowest total tax burden. UAE and other Gulf states cluster at the origin.
            </p>
            <ResponsiveContainer width="100%" height={500}>
              <ScatterChart margin={{ top: 10, right: 30, bottom: 20, left: 10 }}>
                <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.04)" />
                <XAxis dataKey="incomeTax" name="Income Tax" tick={{ fill: "#6a6a8a", fontSize: 11 }} domain={[0, 60]}
                  label={{ value: "Income Tax %", position: "bottom", fill: "#6a6a8a", fontSize: 12 }}
                  tickFormatter={v => `${v}%`}
                />
                <YAxis dataKey="capitalGains" name="Capital Gains" tick={{ fill: "#6a6a8a", fontSize: 11 }} domain={[0, 50]}
                  label={{ value: "Capital Gains %", angle: -90, position: "insideLeft", fill: "#6a6a8a", fontSize: 12 }}
                  tickFormatter={v => `${v}%`}
                />
                <Tooltip content={<CustomTooltip />} />
                <ReferenceLine x={0} stroke="rgba(0,201,167,0.3)" strokeDasharray="5 5" />
                <ReferenceLine y={0} stroke="rgba(0,201,167,0.3)" strokeDasharray="5 5" />
                <Scatter data={filteredData}>
                  {filteredData.map((d, i) => (
                    <Cell
                      key={i}
                      fill={REGION_COLORS[d.region] || "#888"}
                      opacity={highlightUAE && d.country === "UAE" ? 1 : 0.7}
                      r={highlightUAE && d.country === "UAE" ? 10 : 6}
                    />
                  ))}
                </Scatter>
              </ScatterChart>
            </ResponsiveContainer>
            <div style={{ display: "flex", gap: 16, justifyContent: "center", marginTop: 12 }}>
              {Object.entries(REGION_COLORS).map(([r, c]) => (
                <div key={r} style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 11, color: "#6a6a8a" }}>
                  <div style={{ width: 10, height: 10, borderRadius: "50%", background: c }} />
                  {r}
                </div>
              ))}
            </div>
          </div>
        )}

        {/* Tab 2: Regional averages */}
        {activeTab === 2 && (
          <div style={{ display: "flex", gap: 20, flexWrap: "wrap" }}>
            <div style={{
              flex: "1 1 400px",
              background: "rgba(255,255,255,0.02)",
              border: "1px solid rgba(255,255,255,0.05)",
              borderRadius: 12, padding: 20,
            }}>
              <h3 style={{ fontSize: 14, color: "#aaa", fontWeight: 600, marginBottom: 12 }}>Regional Average Tax Rates</h3>
              <ResponsiveContainer width="100%" height={350}>
                <ComposedChart data={regionData} margin={{ top: 10, right: 20, bottom: 10, left: 0 }}>
                  <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.04)" />
                  <XAxis dataKey="region" tick={{ fill: "#6a6a8a", fontSize: 11 }} />
                  <YAxis tick={{ fill: "#6a6a8a", fontSize: 11 }} tickFormatter={v => `${v}%`} />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend wrapperStyle={{ fontSize: 12 }} />
                  <Area type="monotone" dataKey="avgIncome" name="Avg Income Tax %" fill="rgba(255,107,107,0.15)" stroke="#FF6B6B" />
                  <Bar dataKey="avgGains" name="Avg Capital Gains %" fill="#8338EC" radius={[4, 4, 0, 0]} barSize={40} opacity={0.8} />
                  <Line type="monotone" dataKey="avgIncome" name="Income trend" stroke="#FF6B6B" dot={{ r: 5 }} strokeWidth={2} />
                </ComposedChart>
              </ResponsiveContainer>
            </div>
            <div style={{
              flex: "1 1 300px",
              background: "rgba(255,255,255,0.02)",
              border: "1px solid rgba(255,255,255,0.05)",
              borderRadius: 12, padding: 20,
            }}>
              <h3 style={{ fontSize: 14, color: "#aaa", fontWeight: 600, marginBottom: 12 }}>Regional Radar</h3>
              <ResponsiveContainer width="100%" height={350}>
                <RadarChart data={regionData}>
                  <PolarGrid stroke="rgba(255,255,255,0.08)" />
                  <PolarAngleAxis dataKey="region" tick={{ fill: "#6a6a8a", fontSize: 11 }} />
                  <PolarRadiusAxis tick={{ fill: "#6a6a8a", fontSize: 9 }} />
                  <Radar name="Avg Income Tax" dataKey="avgIncome" stroke="#FF6B6B" fill="#FF6B6B" fillOpacity={0.2} />
                  <Radar name="Avg Capital Gains" dataKey="avgGains" stroke="#8338EC" fill="#8338EC" fillOpacity={0.2} />
                  <Legend wrapperStyle={{ fontSize: 12 }} />
                </RadarChart>
              </ResponsiveContainer>
            </div>
          </div>
        )}

        {/* Tab 3: Savings calculator */}
        {activeTab === 3 && (
          <div>
            <div style={{
              background: "rgba(0,201,167,0.05)",
              border: "1px solid rgba(0,201,167,0.15)",
              borderRadius: 12, padding: 20, marginBottom: 20,
            }}>
              <h3 style={{ fontSize: 14, color: "#00C9A7", fontWeight: 700, margin: "0 0 16px" }}>
                How much would you save in the UAE?
              </h3>
              <div style={{ display: "flex", gap: 24, flexWrap: "wrap", alignItems: "flex-end" }}>
                <div>
                  <label style={{ fontSize: 11, color: "#6a6a8a", fontFamily: "'Space Mono', monospace", display: "block", marginBottom: 6 }}>
                    ANNUAL SALARY ($)
                  </label>
                  <input type="number" value={salary} onChange={e => setSalary(+e.target.value)} style={{
                    background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)",
                    borderRadius: 6, padding: "8px 14px", color: "#fff", fontSize: 16, fontWeight: 700,
                    width: 180, fontFamily: "'Space Mono', monospace",
                  }} />
                </div>
                <div>
                  <label style={{ fontSize: 11, color: "#6a6a8a", fontFamily: "'Space Mono', monospace", display: "block", marginBottom: 6 }}>
                    ANNUAL CAPITAL GAINS ($)
                  </label>
                  <input type="number" value={gains} onChange={e => setGains(+e.target.value)} style={{
                    background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)",
                    borderRadius: 6, padding: "8px 14px", color: "#fff", fontSize: 16, fontWeight: 700,
                    width: 180, fontFamily: "'Space Mono', monospace",
                  }} />
                </div>
                <div style={{ fontSize: 13, color: "#6a6a8a" }}>
                  Total income: <strong style={{ color: "#fff" }}>${(salary + gains).toLocaleString()}</strong>
                </div>
              </div>
            </div>

            <div style={{
              background: "rgba(255,255,255,0.02)",
              border: "1px solid rgba(255,255,255,0.05)",
              borderRadius: 12, padding: 20,
            }}>
              <h4 style={{ fontSize: 13, color: "#aaa", margin: "0 0 12px" }}>Total Tax Paid by Country (lower = better)</h4>
              <ResponsiveContainer width="100%" height={500}>
                <BarChart data={savingsData} margin={{ top: 10, right: 20, left: 10, bottom: 80 }}>
                  <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.04)" />
                  <XAxis dataKey="country" angle={-45} textAnchor="end" tick={{ fill: "#6a6a8a", fontSize: 11 }} interval={0} height={80} />
                  <YAxis tick={{ fill: "#6a6a8a", fontSize: 11 }} tickFormatter={v => `$${(v / 1000).toFixed(0)}k`} />
                  <Tooltip
                    content={({ active, payload }) => {
                      if (!active || !payload?.length) return null;
                      const d = payload[0].payload;
                      const { incomeTaxPaid, gainsTaxPaid, totalTax } = calcSavings(d);
                      return (
                        <div style={{
                          background: "rgba(15,15,25,0.95)", border: "1px solid rgba(255,255,255,0.1)",
                          borderRadius: 8, padding: "12px 16px", fontSize: 13, backdropFilter: "blur(10px)",
                        }}>
                          <p style={{ color: "#fff", fontWeight: 700, marginBottom: 6 }}>{d.country}</p>
                          <p style={{ color: "#FF6B6B", margin: "3px 0" }}>Income tax: ${incomeTaxPaid.toLocaleString(undefined, { maximumFractionDigits: 0 })}</p>
                          <p style={{ color: "#8338EC", margin: "3px 0" }}>Capital gains tax: ${gainsTaxPaid.toLocaleString(undefined, { maximumFractionDigits: 0 })}</p>
                          <p style={{ color: "#FFBE0B", margin: "3px 0", fontWeight: 700 }}>Total: ${totalTax.toLocaleString(undefined, { maximumFractionDigits: 0 })}</p>
                          <p style={{ color: "#00C9A7", margin: "6px 0 0", fontWeight: 700 }}>
                            Save ${totalTax.toLocaleString(undefined, { maximumFractionDigits: 0 })} vs UAE
                          </p>
                        </div>
                      );
                    }}
                  />
                  <Bar dataKey="totalTax" name="Total Tax Paid" radius={[4, 4, 0, 0]}>
                    {savingsData.map((d, i) => (
                      <Cell
                        key={i}
                        fill={d.country === "UAE" ? "#00C9A7" :
                          d.totalTax < 50000 ? "#3A86FF" :
                          d.totalTax < 150000 ? "#FFBE0B" : "#FF6B6B"}
                        opacity={0.85}
                      />
                    ))}
                  </Bar>
                </BarChart>
              </ResponsiveContainer>
            </div>
          </div>
        )}

        {/* Update log */}
        {updateLog.length > 0 && (
          <div style={{
            marginTop: 20, padding: 16,
            background: "rgba(255,255,255,0.02)",
            border: "1px solid rgba(255,255,255,0.05)",
            borderRadius: 10,
          }}>
            <div style={{ fontSize: 11, color: "#6a6a8a", fontFamily: "'Space Mono', monospace", letterSpacing: 1, marginBottom: 8 }}>
              UPDATE LOG
            </div>
            {updateLog.slice(-5).map((log, i) => (
              <div key={i} style={{ fontSize: 12, color: "#8a8aa0", margin: "4px 0" }}>
                <span style={{ color: "#00C9A7", fontFamily: "'Space Mono', monospace" }}>
                  [{log.time.toLocaleTimeString()}]
                </span>{" "}
                {log.msg}
              </div>
            ))}
          </div>
        )}

        <div style={{
          marginTop: 24, padding: "16px 0",
          borderTop: "1px solid rgba(255,255,255,0.05)",
          fontSize: 11, color: "#4a4a6a", fontFamily: "'Space Mono', monospace",
          textAlign: "center",
        }}>
          Data represents top marginal rates as of 2025–2026. Rates may vary by income bracket, residency status, and asset type.
          Click "AI Update Rates" to fetch the latest data via web search.
        </div>
      </div>
    </div>
  );
}
