import { useState, useEffect, useMemo, useRef } from "react";
import { Card, CardHeader, CardContent, CardTitle } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";
import { Separator } from "@/components/ui/separator";
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";
import { Input } from "@/components/ui/input";
import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog";
import { Tooltip, TooltipContent, TooltipProvider, TooltipTrigger } from "@/components/ui/tooltip";
import {
  Mail,
  Phone,
  MapPin,
  Linkedin,
  Download,
  Printer,
  Moon,
  Sun,
  ExternalLink,
  GraduationCap,
  Briefcase,
  Wrench,
  Star,
  FolderGit2,
  Users,
  Search,
  Filter,
  Copy,
  LayoutGrid,
  ListTree,
  FileDown,
  Code2,
} from "lucide-react";
import { motion, AnimatePresence, MotionConfig, useReducedMotion, useScroll, useSpring } from "framer-motion";

// --------------------
// Toast shim (safe fallback)
// --------------------
function useSafeToast() {
  return {
    toast: ({ title, description }: { title?: string; description?: string }) => {
      try {
        console.info("Toast:", title ?? description ?? "");
      } catch {}
    },
  };
}

// --------------------
// Design tokens (premium)
// --------------------
const tokens = {
  accentRing: "ring-1 ring-primary/20",
  cardHover:
    "relative overflow-hidden hover:shadow-2xl hover:shadow-primary/10 hover:-translate-y-[1px] transition-all duration-300",
  luxeBorder:
    "border border-zinc-200/60 dark:border-zinc-800/60 bg-gradient-to-b from-white/40 to-white/5 dark:from-zinc-900/40 dark:to-zinc-900/10 backdrop-blur",
};

// --------------------
// Profile content (edit to update site)
// --------------------
const profile = {
  name: "Raunak Mane",
  title: "Industrial Engineering • Ops & Supply Chain • Data‑Driven Manufacturing",
  summary:
    "I’m an Industrial Engineering student who learns fast, listens well, and ships what matters. I’ve improved real operations by combining lean methods with practical analytics—automating reporting, clarifying bottlenecks, and helping teams make confident decisions. I care about craft, iterate with humility, and measure results.",
  location: "Dallas–Fort Worth, TX",
  email: "raunakmane7@gmail.com",
  phone: "+1 (806) 317-6283",
  linkedin: "https://www.linkedin.com/in/raunak-mane79",
  pdfHref: "/mnt/data/Raunak M. Resume.pdf",
  portfolioHref: "/portfolio.zip",
  education: [
    {
      school: "Texas Tech University",
      place: "Lubbock, Texas",
      degree: "B.S. in Industrial Engineering",
      gpa: "GPA: 3.9",
      date: "May 2026",
    },
  ],
  experience: [
    {
      id: "exide",
      company: "Exide Industries Ltd.",
      role: "Operations Analyst Intern (Summer 2025)",
      date: "May 2025 – Aug 2025",
      tags: ["OEE", "Lean", "Power BI", "Excel", "Throughput"],
      bullets: [
        "Analyzed 300+ production cycles on automated lines; modeled OEE, cycle time & downtime trends.",
        "Applied Lean Six Sigma GB (Pareto, FMEA, RCA) to isolate causes behind 15% minor stoppages.",
        "Built Power BI dashboards & Excel trackers for automated KPI reporting; ~20% faster reporting.",
      ],
    },
    {
      id: "rawls",
      company: "Rawls College of Business (Ops & SCM)",
      role: "Editorial & Research Assistant",
      date: "Aug 2023 – Present",
      tags: ["JSCM", "Workflow", "Automation", "Excel"],
      bullets: [
        "Coordinated 2,200+ manuscripts & 750+ reviewers for JSCM; improved editorial throughput ~35%.",
        "Supported SRSRP data ops with analysis & tooling across 6 departments.",
      ],
    },
    {
      id: "param",
      company: "Param Construction Pvt. Ltd.",
      role: "Project Management Intern",
      date: "Jun 2021 – Jun 2022",
      tags: ["Scheduling", "Vendors", "AutoCAD", "Budgeting"],
      bullets: [
        "Oversaw ops across 3 sites; managed 40+ inventory items to avoid stockouts.",
        "Reviewed 15+ AutoCAD drawings; coordinated with 12+ vendors & 10+ engineers.",
      ],
    },
  ],
  projects: [
    {
      id: "leanops",
      name: "LeanOps: OEE Improvement Project",
      date: "Jul 2025",
      tags: ["DMAIC", "OEE", "Excel", "Power BI", "Kaizen"],
      blurb:
        "End‑to‑end OEE optimization using DMAIC; automated KPI pipelines; reduced waste and stabilized throughput for packaging & dispatch lines.",
      details: [
        "Analyzed 90 days of Packaging & Dispatch data; identified 15% downtime & 8% speed loss.",
        "Automated OEE tracking; −30% reporting effort; applied Seven Muda to remove waste.",
        "Proposed dedicated maintenance, optimized breaks, & real‑time error logging; 2‑person headcount reduction with no output loss; OEE 72% → 83% target.",
      ],
    },
    {
      id: "sonic",
      name: "Optimizing Operations at Sonic Drive‑In",
      date: "Nov 2024",
      tags: ["Lean", "5S", "Layout", "Time Study"],
      blurb:
        "Retail ops improvement using Lean/5S; time‑motion study, layout redesign, and change management to drive service lead‑time down.",
      details: [
        "4‑week workflow/layout improvement using Lean & 5S; ~15% lead‑time reduction.",
        "Interviewed 10+ employees; targeted improvements raised CSAT & reduced fatigue.",
      ],
    },
  ],
  certs: ["IISE Lean Six Sigma Green Belt"],
  techSkills: [
    "Python",
    "Power BI",
    "Advanced Excel",
    "SQL",
    "RStudio",
    "JMP",
    "MATLAB",
    "Gurobi",
    "Minitab",
    "AutoCAD",
    "Autodesk Inventor",
    "SolidCAM",
    "3D Printing",
    "Data Analysis",
    "Process Optimization",
    "Data Visualization",
    "Time & Motion Study",
    "Lean Manufacturing",
  ],
  proSkills: [
    "Project Management",
    "Workflow Planning",
    "Resource Allocation",
    "Budgeting & Cost Estimation",
    "Demand Forecasting",
    "Cost Analysis",
    "Quality Assurance",
    "Risk Management",
    "KPI Design",
    "Continuous Improvement",
    "Kaizen",
    "Operations Research",
    "Cross‑Functional Collaboration",
  ],
  leadership: [
    { org: "Robotic & Advanced Tech Society", role: "Mechanical Lead" },
    { org: "Students for Global Connections", role: "Recruitment & Operations Head" },
    { org: "Institute of Industrial & Systems Engineers (IISE)", role: "Active Member" },
  ],
  courses: [
    // TECHNICAL
    { code: "IE 2311", title: "Computing for Industrial Engineers", term: "Fall 2023", credits: 3, cat: "Technical" },
    { code: "IE 2341", title: "Engineering Statistics I", term: "Fall 2023", credits: 3, cat: "Technical" },
    { code: "IE 2401", title: "Work Design for Production Operations", term: "Spring 2024", credits: 4, cat: "Technical" },
    { code: "IE 3311", title: "Deterministic Operations Research", term: "Fall 2024", credits: 3, cat: "Technical" },
    { code: "IE 3312", title: "Probabilistic Operations Research", term: "Spring 2025", credits: 3, cat: "Technical" },
    { code: "IE 3328", title: "Manufacturing Systems Control", term: "Spring 2025", credits: 3, cat: "Technical" },
    { code: "IE 3342", title: "Engineering Statistics II", term: "Spring 2025", credits: 3, cat: "Technical" },
    { code: "IE 3351", title: "Manufacturing Engineering I", term: "Spring 2025", credits: 3, cat: "Technical" },
    { code: "IE 4320", title: "Fundamentals of Systems", term: "Spring 2025", credits: 3, cat: "Technical" },
    { code: "IE 4316", title: "Simulation Systems Modeling", term: "Fall 2025 (IP)", credits: 3, cat: "Technical" },
    { code: "IE 4351", title: "Facilities Planning and Design", term: "Fall 2025 (IP)", credits: 3, cat: "Technical" },
    { code: "IE 4331", title: "Statistical Methods in Semiconductor Mfg. (Individual Studies)", term: "Fall 2025 (IP)", credits: 3, cat: "Technical" },
    { code: "ME 3311", title: "Materials Science", term: "Fall 2024", credits: 3, cat: "Technical" },
    { code: "CE 2301", title: "Statics", term: "Fall 2024 (Transfer)", credits: 3, cat: "Technical" },

    // CORE
    { code: "MATH 1451", title: "Calculus I with Applications", term: "Fall 2022", credits: 4, cat: "Core" },
    { code: "MATH 1452", title: "Calculus II with Applications", term: "Spring 2023", credits: 4, cat: "Core" },
    { code: "MATH 2360", title: "Linear Algebra", term: "Fall 2023", credits: 3, cat: "Core" },
    { code: "MATH 2450", title: "Calculus III with Applications (Transfer)", term: "Summer 2023", credits: 4, cat: "Core" },
    { code: "PHYS 1408", title: "Principles of Physics I", term: "Spring 2023", credits: 4, cat: "Core" },
    { code: "PHYS 2401", title: "Principles of Physics II", term: "Fall 2023", credits: 4, cat: "Core" },
    { code: "CHEM 1307", title: "Principles of Chemistry I", term: "Fall 2023", credits: 3, cat: "Core" },
    { code: "CHEM 1107", title: "Experimental Chemistry I", term: "Spring 2024", credits: 1, cat: "Core" },

    // PROFESSIONAL
    { code: "IE 3329", title: "Fundamentals of Project Management", term: "Fall 2024", credits: 3, cat: "Professional" },
    { code: "ENGR 2392", title: "Engineering Ethics & Impact on Society", term: "Fall 2024", credits: 3, cat: "Professional" },
    { code: "ENGR 1110", title: "Engineering Seminar", term: "Spring 2023", credits: 1, cat: "Professional" },
    { code: "ME 2207", title: "Engineering Graphics", term: "Spring 2024", credits: 2, cat: "Professional" },

    // OTHER / GENERAL ED
    { code: "COMS 2300", title: "Public Speaking", term: "Fall 2022", credits: 3, cat: "Other" },
    { code: "ENGL 1301", title: "Essentials of College Rhetoric", term: "Fall 2022", credits: 3, cat: "Other" },
    { code: "ENGL 1302", title: "Advanced College Rhetoric", term: "Spring 2023", credits: 3, cat: "Other" },
    { code: "HIST 2300", title: "History of the U.S. to 1877", term: "Spring 2024", credits: 3, cat: "Other" },
    { code: "HIST 2301", title: "History of the U.S. Since 1877", term: "Fall 2025 (IP)", credits: 3, cat: "Other" },
    { code: "POLS 1301", title: "American Government", term: "Fall 2022", credits: 3, cat: "Other" },
    { code: "POLS 2306", title: "Texas Politics & Topics (Transfer)", term: "Summer 2023", credits: 3, cat: "Other" },
    { code: "SOC 1301", title: "Introduction to Sociology", term: "Spring 2023", credits: 3, cat: "Other" },
    { code: "LARC 1302", title: "Intro to Landscape Architecture", term: "Spring 2023", credits: 3, cat: "Other" },
    { code: "ENGR 1320", title: "Bio‑Inspired Design", term: "Fall 2022", credits: 3, cat: "Other" },
    { code: "ENGR 1330", title: "Computational Thinking with Data Science", term: "Fall 2023", credits: 3, cat: "Other" },
  ],
  interactiveProjects: [
    {
      title: "Supply Chain Simulator (Discrete-Time, Base-Stock)",
      href: "/mnt/data/supply_chain_simulator_html_framework-2.html",
      description:
        "Four‑echelon supply chain with tunable lead times, demand models (Poisson/Normal), KPI tracking and vendor comparison sandbox.",
      tech: ["HTML", "Tailwind", "Chart.js", "Discrete‑Event", "Base‑Stock"],
    },
    {
      title: "Personal Finance Studio (Local, Private, Excel Export)",
      href: "/mnt/data/personal_finance_web_app_single_file_html_excel_export.html",
      description:
        "Zero‑backend personal finance app with accounts, budgets, reports, and one‑click export to Excel/CSV.",
      tech: ["HTML", "Chart.js", "SheetJS", "LocalStorage"],
    },
  ],
};

// --------------------
// Theme
// --------------------
function useTheme() {
  const [theme, setTheme] = useState("light");
  useEffect(() => {
    const stored = localStorage.getItem("theme");
    if (stored === "dark" || stored === "light") setTheme(stored);
  }, []);
  useEffect(() => {
    const root = document.documentElement;
    if (theme === "dark") root.classList.add("dark");
    else root.classList.remove("dark");
    localStorage.setItem("theme", theme);
  }, [theme]);
  return { theme, setTheme };
}

// --------------------
// Scroll progress bar
// --------------------
function ScrollProgress() {
  const { scrollYProgress } = useScroll();
  const scaleX = useSpring(scrollYProgress, { stiffness: 120, damping: 24, mass: 0.2 });
  return <motion.div style={{ scaleX }} className="fixed left-0 top-0 z-50 h-1 w-full origin-left bg-primary/60" />;
}

// --------------------
// Tilt wrapper (reduced tilt)
// --------------------
function TiltCard({ className, children, onClick }: any) {
  const ref = useRef<HTMLDivElement | null>(null);
  const prefers = useReducedMotion();
  const handle = (e: any) => {
    if (!ref.current || prefers) return;
    const r = ref.current.getBoundingClientRect();
    const px = (e.clientX - r.left) / r.width - 0.5;
    const py = (e.clientY - r.top) / r.height - 0.5;
    const rx = (py * -3).toFixed(2);
    const ry = (px * 4).toFixed(2);
    ref.current.style.transform = `perspective(1000px) rotateX(${rx}deg) rotateY(${ry}deg)`;
  };
  const reset = () => {
    if (!ref.current) return;
    ref.current.style.transform = "perspective(1000px) rotateX(0deg) rotateY(0deg)";
  };
  return (
    <Card ref={ref as any} className={className} onMouseMove={handle} onMouseLeave={reset} onClick={onClick}>
      {children}
    </Card>
  );
}

// --------------------
// Monogram SVG (RM)
// --------------------
function RMMonogram({ className = "h-8 w-8" }: { className?: string }) {
  return (
    <svg viewBox="0 0 64 64" className={className} aria-label="RM Monogram" role="img">
      <defs>
        <linearGradient id="rmg" x1="0" x2="1">
          <stop offset="0" stopColor="currentColor" stopOpacity="0.9" />
          <stop offset="1" stopColor="currentColor" stopOpacity="0.6" />
        </linearGradient>
      </defs>
      <rect x="2" y="2" width="60" height="60" rx="14" fill="none" stroke="currentColor" opacity="0.35" />
      <path d="M14 44V20h12c6 0 10 4 10 12s-4 12-10 12H14zm12-8c2.7 0 6-1.4 6-4s-3.3-4-6-4h-8v8h8z" fill="url(#rmg)" />
      <path d="M38 44V20h6l8 10 8-10h6v24h-6V31l-8 10-8-10v13h-6z" fill="url(#rmg)" />
    </svg>
  );
}

// --------------------
// Interactive Projects Section (with modal preview)
// --------------------
function InteractiveProjectsSection({
  items,
}: {
  items: Array<{ title: string; href?: string; description?: string; tech?: string[] }>;
}) {
  const [preview, setPreview] = useState<{ title: string; href: string } | null>(null);

  if (!items || items.length === 0) {
    return (
      <Card className={`${tokens.luxeBorder} ${tokens.accentRing}`}>
        <CardHeader className="pb-2">
          <CardTitle className="flex items-center gap-2 text-base">
            <Code2 className="h-4 w-4" /> Interactive Projects
          </CardTitle>
        </CardHeader>
        <CardContent>
          <p className="text-sm text-muted-foreground">
            Share your interactive HTML projects and I’ll wire them up here with live previews (modal) and new‑tab links.
          </p>
        </CardContent>
      </Card>
    );
  }

  return (
    <>
      <div className="grid gap-6 md:grid-cols-2">
        {items.map((p, i) => (
          <Card key={i} className={`${tokens.luxeBorder} ${tokens.accentRing} ${tokens.cardHover}`}>
            <CardHeader className="pb-2">
              <CardTitle className="text-base flex items-center gap-2">
                <Code2 className="h-4 w-4" /> {p.title}
              </CardTitle>
            </CardHeader>
            <CardContent>
              {p.description && (
                <p className="text-sm text-muted-foreground mb-3">{p.description}</p>
              )}
              {p.tech && (
                <div className="mb-3 flex flex-wrap gap-2">
                  {p.tech.map((t) => (
                    <Badge key={t} variant="secondary">
                      {t}
                    </Badge>
                  ))}
                </div>
              )}
              <div className="flex items-center gap-2">
                {p.href && (
                  <>
                    <Button
                      size="sm"
                      variant="default"
                      onClick={() => setPreview({ title: p.title, href: p.href! })}
                    >
                      Preview
                    </Button>
                    <a href={p.href} target="_blank" rel="noreferrer">
                      <Button size="sm" variant="secondary">
                        Open in new tab
                      </Button>
                    </a>
                  </>
                )}
              </div>
            </CardContent>
          </Card>
        ))}
      </div>

      <Dialog open={!!preview} onOpenChange={() => setPreview(null)}>
        <DialogContent className="max-w-5xl h-[80vh]">
          <DialogHeader>
            <DialogTitle className="text-lg">{preview?.title}</DialogTitle>
          </DialogHeader>
          {preview && (
            <iframe
              src={preview.href}
              className="w-full h-full rounded-md border"
              sandbox="allow-scripts allow-forms allow-same-origin"
            />
          )}
        </DialogContent>
      </Dialog>
    </>
  );
}

// --------------------
// Courses Section
// --------------------
function CoursesSection({
  courses,
  query,
  setQuery,
}: {
  courses: any[];
  query: string;
  setQuery: (q: string) => void;
}) {
  const [cat, setCat] = useState("All");
  const [sortBy, setSortBy] = useState("term"); // term | az | credits

  const cats = useMemo(() => {
    const all: Record<string, number> = { All: courses.length };
    for (const c of courses) all[c.cat] = (all[c.cat] || 0) + 1;
    return all;
  }, [courses]);

  const termRank = (term: string) => {
    const map: Record<string, number> = {
      "Fall 2025 (IP)": 2025.75,
      "Fall 2025": 2025.75,
      "Spring 2025": 2025.25,
      "Fall 2024 (Transfer)": 2024.75,
      "Fall 2024": 2024.75,
      "Spring 2024": 2024.25,
      "Fall 2023": 2023.75,
      "Summer 2023": 2023.5,
      "Spring 2023": 2023.25,
      "Fall 2022": 2022.75,
    };
    return map[term] ?? 0;
  };

  const filtered = useMemo(
    () =>
      courses
        .filter((c) => cat === "All" || c.cat === cat)
        .filter((c) =>
          !query || `${c.code} ${c.title} ${c.term} ${c.cat}`.toLowerCase().includes(query.toLowerCase())
        ),
    [courses, cat, query]
  );

  const sorted = useMemo(() => {
    const copy = [...filtered];
    if (sortBy === "term") copy.sort((a, b) => termRank(b.term) - termRank(a.term));
    if (sortBy === "az") copy.sort((a, b) => a.title.localeCompare(b.title));
    if (sortBy === "credits") copy.sort((a, b) => b.credits - a.credits);
    return copy;
  }, [filtered, sortBy]);

  return (
    <Card className={`${tokens.cardHover} ${tokens.accentRing} ${tokens.luxeBorder}`}>
      <CardHeader className="pb-3">
        <CardTitle className="text-base flex items-center gap-2">
          <GraduationCap className="h-4 w-4" /> Completed & In‑Progress Courses
        </CardTitle>
      </CardHeader>
      <CardContent>
        <div className="flex flex-wrap items-center gap-2 mb-4">
          {Object.entries(cats).map(([k, v]) => (
            <Badge
              key={k}
              variant={cat === k ? "default" : "secondary"}
              className="cursor-pointer"
              onClick={() => setCat(k)}
            >
              {k} ({v as number})
            </Badge>
          ))}
          <div className="ml-auto flex items-center gap-2 text-sm">
            <span className="text-muted-foreground">Sort</span>
            <select
              value={sortBy}
              onChange={(e) => setSortBy(e.target.value)}
              className="rounded-md border bg-background px-2 py-1"
            >
              <option value="term">By Term (new→old)</option>
              <option value="az">A → Z</option>
              <option value="credits">Credits (high→low)</option>
            </select>
          </div>
        </div>

        <div className="grid gap-3 md:grid-cols-2 lg:grid-cols-3">
          {sorted.map((c, i) => {
            const inProgress = /\(IP\)/.test(c.term);
            return (
              <motion.div key={`${c.code}-${i}`} initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}>
                <div className="rounded-xl border p-4 hover:shadow-sm transition">
                  <div className="flex items-center justify-between gap-2">
                    <div className="font-medium">
                      {c.code} • {c.title}
                    </div>
                    <div className="flex items-center gap-2">
                      {inProgress && <Badge variant="default">In progress</Badge>}
                      <Badge variant="outline">{c.cat}</Badge>
                    </div>
                  </div>
                  <div className="mt-1 text-xs text-muted-foreground">
                    {c.term} • {c.credits} credits
                  </div>
                </div>
              </motion.div>
            );
          })}
        </div>

        {sorted.length === 0 && (
          <p className="text-sm text-muted-foreground mt-4">No courses match your filters.</p>
        )}
      </CardContent>
    </Card>
  );
}

// --------------------
// Main component
// --------------------
export default function ResumeSite() {
  const { theme, setTheme } = useTheme();
  const { toast } = useSafeToast();
  const prefersReduced = useReducedMotion();
  const [tab, setTab] = useState("overview");
  const [query, setQuery] = useState("");
  const [layout, setLayout] = useState("cards");
  const [expanded, setExpanded] = useState<{ [key: string]: boolean }>({});
  const [activeProject, setActiveProject] = useState<any>(null);
  const searchInputRef = useRef<HTMLInputElement | null>(null);

  // --- DEV TESTS (runtime assertions in console) ---
  useEffect(() => {
    try {
      console.group("ResumeSite tests");
      // projects
      console.assert(Array.isArray(profile.projects) && profile.projects.length > 0, "projects non-empty");
      profile.projects.forEach((p) => {
        console.assert(p.id && p.name, `project missing id/name: ${JSON.stringify(p)}`);
        console.assert(Array.isArray(p.tags), `project tags must be array: ${p.id}`);
        console.assert(
          typeof p.blurb === "string" && p.blurb.length > 0,
          `project blurb missing: ${p.id}`
        );
        console.assert(
          Array.isArray(p.details) && p.details.length > 0,
          `project details missing: ${p.id}`
        );
      });
      // courses
      const seenCats = new Set<string>();
      console.assert(Array.isArray(profile.courses) && profile.courses.length > 0, "courses non-empty");
      profile.courses.forEach((c) => {
        console.assert(!!c.code && !!c.title && !!c.term, `course missing fields: ${JSON.stringify(c)}`);
        seenCats.add(c.cat);
      });
      ["Technical", "Professional", "Core", "Other"].forEach((k) =>
        console.assert(seenCats.has(k), `missing category: ${k}`)
      );
      console.groupEnd();
    } catch {}
  }, []);

  // Keyboard shortcuts: d = theme, k = focus search
  useEffect(() => {
    const onKey = (e: KeyboardEvent) => {
      const key = e.key.toLowerCase();
      if (key === "d") setTheme((t) => (t === "dark" ? "light" : "dark"));
      if (key === "k") {
        e.preventDefault();
        searchInputRef.current?.focus();
      }
    };
    window.addEventListener("keydown", onKey);
    return () => window.removeEventListener("keydown", onKey);
  }, [setTheme]);

  const matches = (text?: string) => !query || (text ?? "").toLowerCase().includes(query.toLowerCase());

  const filteredExperience = useMemo(
    () =>
      profile.experience.filter(
        (ex) =>
          matches(ex.company) ||
          matches(ex.role) ||
          ex.tags.some((t) => matches(t)) ||
          ex.bullets.some((b) => matches(b))
      ),
    [query]
  );
  const filteredProjects = useMemo(
    () =>
      profile.projects.filter(
        (p) => matches(p.name) || matches(p.date) || p.tags.some((t) => matches(t)) || p.details.some((d) => matches(d))
      ),
    [query]
  );

  const toggleExpand = (id: string) => setExpanded((s) => ({ ...s, [id]: !s[id] }));
  const highlight = (text: string) => {
    if (!query) return text;
    const parts = text.split(new RegExp(`(${query})`, "ig"));
    return parts.map((part, i) => (
      <span
        key={i}
        className={part.toLowerCase() === query.toLowerCase() ? "bg-primary/20 rounded px-0.5" : undefined}
      >
        {part}
      </span>
    ));
  };

  const shellVariant = { hidden: { opacity: 0, y: 12 }, show: { opacity: 1, y: 0 } } as const;

  return (
    <MotionConfig>
      <ScrollProgress />
      <TooltipProvider>
        {/* Header */}
        <header className="sticky top-0 z-40 border-b bg-background/70 backdrop-blur-xl supports-[backdrop-filter]:bg-background/50">
          <div className="mx-auto max-w-6xl px-4 py-3 flex items-center justify-between">
            <div className="flex items-center gap-3">
              <RMMonogram className="h-9 w-9" />
              <div>
                {/* Name explicitly black */}
                <h1 className="text-lg font-semibold leading-tight text-black">{profile.name}</h1>
                <p className="text-sm text-muted-foreground">{profile.title}</p>
              </div>
            </div>
            <div className="flex items-center gap-2">
              <Tooltip>
                <TooltipTrigger asChild>
                  <Button variant="outline" size="icon" onClick={() => window.print()} title="Print">
                    <Printer className="h-4 w-4" />
                  </Button>
                </TooltipTrigger>
                <TooltipContent>Print (⌘/Ctrl+P)</TooltipContent>
              </Tooltip>
              <a href={profile.pdfHref} target="_blank" rel="noreferrer">
                <Button variant="default" className="gap-2" title="Download PDF">
                  <Download className="h-4 w-4" /> <span className="hidden sm:inline">PDF</span>
                </Button>
              </a>
              <a href={profile.portfolioHref} target="_blank" rel="noreferrer">
                <Button variant="secondary" className="gap-2" title="Download Portfolio">
                  <FileDown className="h-4 w-4" /> <span className="hidden sm:inline">Portfolio</span>
                </Button>
              </a>
              <Tooltip>
                <TooltipTrigger asChild>
                  <Button
                    variant="outline"
                    size="icon"
                    onClick={() => setTheme(theme === "dark" ? "light" : "dark")}
                    title="Toggle theme"
                  >
                    {theme === "dark" ? <Sun className="h-4 w-4" /> : <Moon className="h-4 w-4" />}
                  </Button>
                </TooltipTrigger>
                <TooltipContent>Toggle theme (D)</TooltipContent>
              </Tooltip>
            </div>
          </div>
        </header>

        {/* Hero / Contact (no KPI strip; summary instead) */}
        <section className="mx-auto max-w-6xl px-4 pt-8 print:pt-4">
          <motion.div variants={shellVariant} initial="hidden" animate="show">
            <TiltCard
              className={`border-muted-foreground/20 ${tokens.accentRing} ${tokens.luxeBorder} ${tokens.cardHover} group`}
            >
              {/* subtle shine */}
              <span className="pointer-events-none absolute -inset-x-10 -top-1/2 h-40 rotate-12 bg-gradient-to-r from-transparent via-white/15 to-transparent opacity-0 transition group-hover:translate-y-52 group-hover:opacity-100" />
              <CardContent className="p-6 sm:p-8">
                <div className="grid gap-6 sm:grid-cols-3 sm:gap-8">
                  <div className="sm:col-span-2">
                    {/* Name explicitly black */}
                    <h2 className="text-3xl sm:text-4xl font-extrabold tracking-tight mb-2 text-black">
                      {profile.name}
                    </h2>
                    <p className="text-muted-foreground leading-relaxed max-w-prose">{profile.summary}</p>
                    <div className="mt-4 flex flex-wrap gap-2">
                      <Badge variant="secondary">Industrial Engineering</Badge>
                      <Badge variant="secondary">Lean Six Sigma GB</Badge>
                      <Badge variant="secondary">OEE • Power BI • Excel</Badge>
                    </div>
                  </div>
                  <div className="flex flex-col gap-2 text-sm">
                    <div className="inline-flex items-center gap-2">
                      <Mail className="h-4 w-4" />
                      <a className="hover:underline" href={`mailto:${profile.email}`}>
                        {profile.email}
                      </a>
                      <Tooltip>
                        <TooltipTrigger asChild>
                          <Button
                            size="icon"
                            variant="ghost"
                            onClick={() => navigator.clipboard.writeText(profile.email)}
                          >
                            <Copy className="h-4 w-4" />
                          </Button>
                        </TooltipTrigger>
                        <TooltipContent>Copy</TooltipContent>
                      </Tooltip>
                    </div>
                    <div className="inline-flex items-center gap-2">
                      <Phone className="h-4 w-4" /> {profile.phone}
                      <Tooltip>
                        <TooltipTrigger asChild>
                          <Button
                            size="icon"
                            variant="ghost"
                            onClick={() => navigator.clipboard.writeText(profile.phone)}
                          >
                            <Copy className="h-4 w-4" />
                          </Button>
                        </TooltipTrigger>
                        <TooltipContent>Copy</TooltipContent>
                      </Tooltip>
                    </div>
                    <div className="inline-flex items-center gap-2">
                      <MapPin className="h-4 w-4" /> {profile.location}
                    </div>
                    <a
                      className="inline-flex items-center gap-2 hover:underline"
                      href={profile.linkedin}
                      target="_blank"
                      rel="noreferrer"
                    >
                      <Linkedin className="h-4 w-4" /> LinkedIn <ExternalLink className="h-3 w-3" />
                    </a>
                  </div>
                </div>

                {/* Global Search & Layout Switcher */}
                <div className="mt-8 flex flex-col sm:flex-row gap-3 items-start sm:items-center justify-between">
                  <div className="flex w-full sm:w-2/3 items-center gap-2">
                    <Search className="h-4 w-4 text-muted-foreground" />
                    <Input
                      ref={searchInputRef}
                      placeholder="Search anything (experience, projects, skills)… (K)"
                      onKeyDown={(e) => {
                        const t = e.target as HTMLInputElement;
                        if (e.key === "Enter") setQuery(t.value);
                      }}
                    />
                    {query && <Button variant="ghost" onClick={() => setQuery("")}>Clear</Button>}
                  </div>
                  <div className="flex items-center gap-2">
                    <Button
                      variant={layout === "cards" ? "default" : "outline"}
                      onClick={() => setLayout("cards")}
                      className="gap-2"
                    >
                      <LayoutGrid className="h-4 w-4" /> Cards
                    </Button>
                    <Button
                      variant={layout === "timeline" ? "default" : "outline"}
                      onClick={() => setLayout("timeline")}
                      className="gap-2"
                    >
                      <ListTree className="h-4 w-4" /> Timeline
                    </Button>
                  </div>
                </div>
              </CardContent>
            </TiltCard>
          </motion.div>
        </section>

        {/* Tabs */}
        <section className="mx-auto max-w-6xl px-4 py-6">
          <Tabs value={tab} onValueChange={setTab}>
            <div className="relative">
              <TabsList className="relative flex flex-wrap">
                <TabsTrigger value="overview">Overview</TabsTrigger>
                <TabsTrigger value="experience">Experience</TabsTrigger>
                <TabsTrigger value="projects">Projects</TabsTrigger>
                <TabsTrigger value="interactive">Interactive</TabsTrigger>
                <TabsTrigger value="skills">Skills</TabsTrigger>
                <TabsTrigger value="courses">Courses</TabsTrigger>
                <TabsTrigger value="leadership">Leadership</TabsTrigger>
              </TabsList>
              <div className="mt-1 h-[2px] w-full bg-primary/20" />
            </div>

            {/* OVERVIEW */}
            <TabsContent value="overview" className="mt-6">
              <div className="grid gap-6 md:grid-cols-2">
                <motion.div variants={shellVariant} initial="hidden" animate="show">
                  <TiltCard className={`${tokens.cardHover} ${tokens.accentRing} ${tokens.luxeBorder}`}>
                    <CardHeader className="pb-2">
                      <CardTitle className="flex items-center gap-2 text-base">
                        <GraduationCap className="h-4 w-4" /> Education
                      </CardTitle>
                    </CardHeader>
                    <CardContent className="space-y-5">
                      {profile.education.map((e, i) => (
                        <div key={i} className="rounded-xl border p-4 hover:shadow-sm transition">
                          <div className="flex items-center justify-between gap-3">
                            <div>
                              <div className="font-semibold">{e.school}</div>
                              <div className="text-sm text-muted-foreground">{e.place}</div>
                            </div>
                            <div className="text-sm text-muted-foreground">{e.date}</div>
                          </div>
                          <Separator className="my-3" />
                          <div className="text-sm">{e.degree} • {e.gpa}</div>
                        </div>
                      ))}
                    </CardContent>
                  </TiltCard>
                </motion.div>

                <motion.div variants={shellVariant} initial="hidden" animate="show">
                  <TiltCard className={`${tokens.cardHover} ${tokens.accentRing} ${tokens.luxeBorder}`}>
                    <CardHeader className="pb-2">
                      <CardTitle className="flex items-center gap-2 text-base">
                        <Star className="h-4 w-4" /> Certifications
                      </CardTitle>
                    </CardHeader>
                    <CardContent className="flex flex-wrap gap-2">
                      {profile.certs.map((c, i) => (
                        <Badge key={i} variant="default" className="hover:scale-[1.02] transition">
                          {c}
                        </Badge>
                      ))}
                    </CardContent>
                  </TiltCard>
                </motion.div>
              </div>
            </TabsContent>

            {/* EXPERIENCE */}
            <TabsContent value="experience" className="mt-6">
              {layout === "cards" ? (
                <div className="grid gap-6">
                  <AnimatePresence>
                    {filteredExperience.map((job) => (
                      <motion.div
                        key={job.id}
                        initial={{ opacity: 0, y: 8 }}
                        animate={{ opacity: 1, y: 0 }}
                        exit={{ opacity: 0, y: -8 }}
                      >
                        <TiltCard className={`relative ${tokens.cardHover} ${tokens.accentRing} ${tokens.luxeBorder} group`}>
                          <div className="absolute right-4 top-4 text-xs text-muted-foreground">{job.date}</div>
                          <CardHeader className="pb-2">
                            <CardTitle className="text-base flex items-center gap-2">
                              <Briefcase className="h-4 w-4" /> {highlight(job.role)}
                            </CardTitle>
                            <div className="text-sm text-muted-foreground flex items-center justify-between pr-16">
                              <span>{highlight(job.company)}</span>
                            </div>
                          </CardHeader>
                          <CardContent>
                            <div className="mb-3 flex flex-wrap gap-2">
                              {job.tags.map((t) => (
                                <Badge key={t} variant="secondary" className="cursor-pointer" onClick={() => setQuery(t)}>
                                  {t}
                                </Badge>
                              ))}
                            </div>
                            <AnimatePresence initial={false}>
                              {expanded[job.id] ? (
                                <motion.ul
                                  initial={{ height: 0, opacity: 0 }}
                                  animate={{ height: "auto", opacity: 1 }}
                                  exit={{ height: 0, opacity: 0 }}
                                  className="list-disc pl-5 space-y-2 text-sm leading-relaxed"
                                >
                                  {job.bullets.map((b, j) => (
                                    <li key={j}>{highlight(b)}</li>
                                  ))}
                                </motion.ul>
                              ) : (
                                <motion.p
                                  initial={{ opacity: 0 }}
                                  animate={{ opacity: 1 }}
                                  className="text-sm text-muted-foreground"
                                >
                                  Click "More" to expand results & responsibilities.
                                </motion.p>
                              )}
                            </AnimatePresence>
                            <div className="mt-3">
                              <Button variant="outline" onClick={() => toggleExpand(job.id)}>
                                {expanded[job.id] ? "Less" : "More"}
                              </Button>
                            </div>
                          </CardContent>
                        </TiltCard>
                      </motion.div>
                    ))}
                  </AnimatePresence>
                </div>
              ) : (
                <div className="relative border-l pl-6">
                  {filteredExperience.map((job) => (
                    <motion.div key={job.id} initial={{ opacity: 0, x: -8 }} animate={{ opacity: 1, x: 0 }} className="mb-8">
                      <div className="absolute -left-[9px] mt-1 size-3 rounded-full bg-primary shadow" />
                      <div className="flex items-center justify-between">
                        <div className="font-medium">
                          {job.role} • <span className="text-muted-foreground">{job.company}</span>
                        </div>
                        <div className="text-sm text-muted-foreground">{job.date}</div>
                      </div>
                      <div className="mt-2 flex flex-wrap gap-2">
                        {job.tags.map((t) => (
                          <Badge key={t} variant="secondary" className="cursor-pointer" onClick={() => setQuery(t)}>
                            {t}
                          </Badge>
                        ))}
                      </div>
                      <div className="mt-2">
                        <Button variant="ghost" size="sm" onClick={() => toggleExpand(job.id)}>
                          {expanded[job.id] ? "Hide details" : "Show details"}
                        </Button>
                        <AnimatePresence>
                          {expanded[job.id] && (
                            <motion.ul
                              initial={{ height: 0, opacity: 0 }}
                              animate={{ height: "auto", opacity: 1 }}
                              exit={{ height: 0, opacity: 0 }}
                              className="list-disc pl-5 space-y-2 text-sm leading-relaxed mt-2"
                            >
                              {job.bullets.map((b, j) => (
                                <li key={j}>{highlight(b)}</li>
                              ))}
                            </motion.ul>
                          )}
                        </AnimatePresence>
                      </div>
                    </motion.div>
                  ))}
                </div>
              )}
            </TabsContent>

            {/* PROJECTS */}
            <TabsContent value="projects" className="mt-6">
              <div className="grid gap-6 md:grid-cols-2">
                {filteredProjects.map((p) => (
                  <motion.div key={p.id} initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}>
                    <TiltCard
                      className={`cursor-pointer ${tokens.cardHover} ${tokens.accentRing} ${tokens.luxeBorder}`}
                      onClick={() => setActiveProject(p)}
                    >
                      <CardHeader className="pb-2">
                        <CardTitle className="text-base flex items-center gap-2">
                          <FolderGit2 className="h-4 w-4" /> {highlight(p.name)}
                        </CardTitle>
                        <div className="text-sm text-muted-foreground">{p.date}</div>
                      </CardHeader>
                      <CardContent>
                        <div className="mb-2 flex flex-wrap gap-2">
                          {p.tags.map((t) => (
                            <Badge
                              key={t}
                              variant="secondary"
                              className="cursor-pointer"
                              onClick={(e) => {
                                e.stopPropagation();
                                setQuery(t);
                              }}
                            >
                              {t}
                            </Badge>
                          ))}
                        </div>
                        <p className="text-sm leading-relaxed">{highlight(p.blurb)}</p>
                      </CardContent>
                    </TiltCard>
                  </motion.div>
                ))}
              </div>

              <Dialog open={!!activeProject} onOpenChange={() => setActiveProject(null)}>
                <DialogContent className="max-w-2xl">
                  <DialogHeader>
                    <DialogTitle className="text-xl">{activeProject?.name}</DialogTitle>
                  </DialogHeader>
                  <ul className="list-disc pl-5 space-y-2 text-sm leading-relaxed">
                    {activeProject?.details.map((d: string, i: number) => (
                      <li key={i}>{highlight(d)}</li>
                    ))}
                  </ul>
                  <div className="mt-3 flex flex-wrap gap-2">
                    {activeProject?.tags.map((t: string) => (
                      <Badge key={t} variant="secondary">
                        {t}
                      </Badge>
                    ))}
                  </div>
                </DialogContent>
              </Dialog>
            </TabsContent>

            {/* INTERACTIVE */}
            <TabsContent value="interactive" className="mt-6">
              <InteractiveProjectsSection items={profile.interactiveProjects} />
            </TabsContent>

            {/* SKILLS */}
            <TabsContent value="skills" className="mt-6">
              <div className="grid gap-6 lg:grid-cols-2">
                <TiltCard className={`${tokens.cardHover} ${tokens.accentRing} ${tokens.luxeBorder}`}>
                  <CardHeader className="pb-2">
                    <CardTitle className="flex items-center gap-2 text-base">
                      <Wrench className="h-4 w-4" /> Technical & Analytical
                    </CardTitle>
                  </CardHeader>
                  <CardContent className="flex flex-wrap gap-2">
                    {profile.techSkills.filter((s) => matches(s)).map((s, i) => (
                      <Badge key={i} variant="secondary" className="cursor-pointer" onClick={() => setQuery(s)}>
                        {s}
                      </Badge>
                    ))}
                  </CardContent>
                </TiltCard>
                <TiltCard className={`${tokens.cardHover} ${tokens.accentRing} ${tokens.luxeBorder}`}>
                  <CardHeader className="pb-2">
                    <CardTitle className="flex items-center gap-2 text-base">
                      <Users className="h-4 w-4" /> Professional & Operational
                    </CardTitle>
                  </CardHeader>
                  <CardContent className="flex flex-wrap gap-2">
                    {profile.proSkills.filter((s) => matches(s)).map((s, i) => (
                      <Badge key={i} variant="outline" className="cursor-pointer" onClick={() => setQuery(s)}>
                        {s}
                      </Badge>
                    ))}
                  </CardContent>
                </TiltCard>
              </div>
              <p className="mt-3 text-xs text-muted-foreground flex items-center gap-2">
                <Filter className="h-3 w-3" /> Tip: Click a skill to filter the whole site.
              </p>
            </TabsContent>

            {/* COURSES */}
            <TabsContent value="courses" className="mt-6">
              <CoursesSection courses={profile.courses} query={query} setQuery={setQuery} />
            </TabsContent>

            {/* LEADERSHIP */}
            <TabsContent value="leadership" className="mt-6">
              <TiltCard className={`${tokens.cardHover} ${tokens.accentRing} ${tokens.luxeBorder}`}>
                <CardHeader className="pb-2">
                  <CardTitle className="text-base">Leadership & Affiliations</CardTitle>
                </CardHeader>
                <CardContent className="space-y-3">
                  {profile.leadership
                    .filter((l) => matches(l.org) || matches(l.role))
                    .map((l, i) => (
                      <div
                        key={i}
                        className="flex items-center justify-between rounded-xl border p-4 hover:shadow-sm transition"
                      >
                        <div>
                          <div className="font-medium">{highlight(l.org)}</div>
                          <div className="text-sm text-muted-foreground">{highlight(l.role)}</div>
                        </div>
                      </div>
                    ))}
                </CardContent>
              </TiltCard>
            </TabsContent>
          </Tabs>
        </section>

        {/* Footer */}
        <footer className="mx-auto max-w-6xl px-4 pb-10 pt-6 text-xs text-muted-foreground print:hidden">
          <Separator className="mb-4" />
          <div className="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
            <div>© {new Date().getFullYear()} {profile.name}. All rights reserved.</div>
            <div className="flex items-center gap-2">
              <a className="underline underline-offset-4" href={profile.linkedin} target="_blank" rel="noreferrer">
                LinkedIn
              </a>
              <span>•</span>
              <a className="underline underline-offset-4" href={`mailto:${profile.email}`}>
                Email
              </a>
              <span>•</span>
              <a className="underline underline-offset-4" href={profile.pdfHref} target="_blank" rel="noreferrer">
                Resume PDF
              </a>
            </div>
          </div>
        </footer>
      </TooltipProvider>
    </MotionConfig>
  );
}
