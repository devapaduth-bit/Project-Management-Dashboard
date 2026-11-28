
<tbody id="project-rows"></tbody>
JavaScript fills it with project rows

:root {
  --brand: #4f46e5;
  --surface: #ffffff;
  --canvas: #f6f8fb;
}

@media (max-width: 720px) {
  .app { display: block; }
  .sidebar { display: none; }
}

{
  name: "Website redesign",
  status: "active",
  owner: "DEVADUTH.P.A",
  due: "2026-11-28",
  progress: 72
}

const rows = document.querySelector("#project-rows");
const search = document.querySelector("#search");


  
