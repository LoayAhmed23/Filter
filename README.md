(async () => {
  // ---- edit these ----
  const FROM = "01/12/2026";            // dd/MM/yyyy
  const TO   = "14/12/2026";
  const CURRENCIES = ["US Dollar", "Euro"];
  // --------------------

  const val = (name) =>
    document.querySelector(`input[name="${name}"]`)?.value;

  const token = val("__RequestVerificationToken");
  const uid = val("uid") || "54010050-4405-48c8-9c56-fe19328e9e65";
  const dsId = val("DataSourceId") || "AAE2ED195E0649EB9C40FF484EC851B6";
  if (!token) return console.error("No token found. Are you on the historical-data page?");

  const body = new URLSearchParams([
    ["__RequestVerificationToken", token],
    ["uid", uid],
    ["DataSourceId", dsId],
    ["FallbackUrl", "/en/economic-research/statistics/exchange-rates/historical-data"],
    ["LanguageName", "en"],
    ["FromDateRaw", FROM],
    ["ToDateRaw", TO],
    ...CURRENCIES.map(c => ["SelectedSelectOptions", c]),
    ...CURRENCIES.map(c => ["multiselect_multipleSelectID", c]),
    ["SubmitAction", "1"],
  ]);

  const r = await fetch("/api/statistics/GetHistoricalData", {
    method: "POST",
    body,
    credentials: "include",
    headers: {
      "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8",
      "X-Requested-With": "XMLHttpRequest",
    },
  });

  console.log("Status:", r.status);
  const text = await r.text();
  try {
    const json = JSON.parse(text);
    console.log(json);
    const rows = Array.isArray(json) ? json : json.data || json.Data || json.result;
    if (Array.isArray(rows)) console.table(rows);
    window.cbeData = json;               // inspect later in Console
  } catch {
    console.log(text.slice(0, 3000));    // HTML or error text
  }
})();