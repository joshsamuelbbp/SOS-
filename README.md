export default function SOSGarageSolutionsWebsite() {
  const services = [
    {
      title: "Garage Clean-Outs",
      desc: "Fast removal of clutter, junk, and unwanted items so you can take your space back.",
    },
    {
      title: "Garage Organization",
      desc: "Simple, clean organizing systems that make your garage usable and easy to maintain.",
    },
    {
      title: "Haul-Away Service",
      desc: "We load, remove, and haul away the mess so you do not have to lift a finger.",
    },
    {
      title: "1-Day Transformations",
      desc: "Most projects are completed in a single day so you get results fast.",
    },
  ];

  const pricing = [
    {
      label: "Light",
      price: "$249",
      detail: "Light clutter",
    },
    {
      label: "Medium",
      price: "$499",
      detail: "Average mess",
    },
    {
      label: "Heavy",
      price: "$799",
      detail: "Packed garage",
    },
  ];

  const steps = [
    "Send photos for a fast quote",
    "Pick your service date",
    "We clean it out and haul it away",
    "Enjoy your garage again",
  ];

  return (
    <div className="min-h-screen bg-white text-zinc-900">
      <section className="relative overflow-hidden border-b border-zinc-200 bg-white">
        <div className="absolute inset-x-0 top-0 h-56 bg-[radial-gradient(circle_at_top,rgba(220,38,38,0.10),transparent_60%)]" />
        <div className="mx-auto max-w-7xl px-6 py-16 md:px-10 md:py-24">
          <div className="grid items-center gap-10 lg:grid-cols-2">
            <div>
              <div className="mb-4 inline-flex items-center rounded-full border border-red-200 bg-red-50 px-4 py-2 text-sm font-semibold tracking-wide text-red-600">
                SOS GARAGE SOLUTIONS
              </div>
              <h1 className="max-w-2xl text-4xl font-black leading-tight tracking-tight text-zinc-950 md:text-6xl">
                Your Garage, <span className="text-red-600">Rescued.</span>
              </h1>
              <p className="mt-5 max-w-xl text-lg leading-8 text-zinc-600">
                Garage clean-outs, junk haul-away, and clean organization systems for homeowners across Volusia County.
              </p>
              <div className="mt-8 flex flex-col gap-4 sm:flex-row">
                <a
                  href="tel:8032718029"
                  className="rounded-2xl bg-red-600 px-6 py-4 text-center text-base font-bold text-white shadow-lg shadow-red-200 transition hover:scale-[1.02] hover:bg-red-500"
                >
                  Call 803-271-8029
                </a>
                <a
                  href="sms:8032718029"
                  className="rounded-2xl border border-zinc-300 bg-white px-6 py-4 text-center text-base font-bold text-zinc-900 transition hover:border-zinc-400 hover:bg-zinc-50"
                >
                  Text for a Quote
                </a>
              </div>
              <div className="mt-8 flex flex-wrap gap-3 text-sm text-zinc-600">
                <span className="rounded-full border border-zinc-200 bg-zinc-50 px-4 py-2">Intro pricing available</span>
                <span className="rounded-full border border-zinc-200 bg-zinc-50 px-4 py-2">Most jobs done in 1 day</span>
                <span className="rounded-full border border-zinc-200 bg-zinc-50 px-4 py-2">Serving Volusia County</span>
              </div>
            </div>

            <div className="grid gap-4 sm:grid-cols-2">
              <div className="rounded-3xl border border-zinc-200 bg-white p-6 shadow-sm">
                <div className="mb-3 text-sm font-semibold uppercase tracking-[0.25em] text-red-600">Spring Special</div>
                <div className="text-3xl font-black text-zinc-950">Garage Clean-Out</div>
                <div className="mt-3 text-zinc-600">Clean-out, haul-away, and organization options for homeowners who want their garage back.</div>
              </div>
              <div className="rounded-3xl border border-red-200 bg-red-600 p-6 text-white shadow-lg shadow-red-200">
                <div className="text-sm font-semibold uppercase tracking-[0.25em] text-red-100">Fast Quote</div>
                <div className="mt-3 text-4xl font-black">Free</div>
                <div className="mt-2 text-red-50">Call or text photos of your garage for a quick estimate.</div>
              </div>
              <div className="rounded-3xl border border-zinc-200 bg-zinc-50 p-6 shadow-sm sm:col-span-2">
                <div className="flex flex-col justify-between gap-6 md:flex-row md:items-center">
                  <div>
                    <div className="text-sm font-semibold uppercase tracking-[0.25em] text-zinc-500">Why People Choose SOS</div>
}
