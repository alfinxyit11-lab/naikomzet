<script setup>
import { computed } from 'vue';
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import {
    Wallet,
    Receipt,
    Package,
    AlertTriangle,
    ArrowRight,
    Plus,
    TrendingUp,
    Clock,
} from 'lucide-vue-next';
import {
    Chart as ChartJS,
    CategoryScale,
    LinearScale,
    BarElement,
    ArcElement,
    Title,
    Tooltip,
    Legend,
} from 'chart.js';
import { Bar, Doughnut } from 'vue-chartjs';

ChartJS.register(CategoryScale, LinearScale, BarElement, ArcElement, Title, Tooltip, Legend);

const props = defineProps({
    kpis: Object,
    period: String,
    chart: Object,
    lowStockProducts: Array,
    topProducts: Array,
    recentTransactions: Array,
});

const page = usePage();
const user = computed(() => page.props.auth?.user);

const formatRupiah = (value) =>
    new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        maximumFractionDigits: 0,
    }).format(value || 0);

const todayLabel = new Date().toLocaleDateString('id-ID', {
    weekday: 'long',
    day: 'numeric',
    month: 'long',
    year: 'numeric',
});

const switchPeriod = (p) => {
    router.get(route('dashboard'), { period: p }, { preserveState: true, preserveScroll: true });
};

const fallbackImg = (e) => {
    e.target.src = '/images/products/default.svg';
};

const barChartData = computed(() => ({
    labels: props.chart?.labels || [],
    datasets: [
        {
            label: 'Omzet (Rp)',
            data: props.chart?.revenues || [],
            backgroundColor: (props.chart?.isCurrent || []).map((curr) =>
                curr ? 'rgba(16, 185, 129, 0.55)' : 'rgba(16, 185, 129, 0.92)'
            ),
            borderRadius: 10,
            barPercentage: 0.65,
        },
    ],
}));

const barChartOptions = {
    responsive: true,
    maintainAspectRatio: false,
    plugins: {
        legend: { display: false },
        tooltip: {
            backgroundColor: '#0f172a',
            padding: 10,
            cornerRadius: 8,
            callbacks: {
                label: (ctx) => `Omzet: ${formatRupiah(ctx.parsed.y)}`,
            },
        },
    },
    scales: {
        x: { grid: { display: false } },
        y: {
            beginAtZero: true,
            grid: { color: '#f1f5f9' },
            ticks: {
                callback: (val) => `Rp ${Number(val).toLocaleString('id-ID')}`,
            },
        },
    },
};

const doughnutData = computed(() => ({
    labels: (props.topProducts || []).map((p) => p.name),
    datasets: [
        {
            data: (props.topProducts || []).map((p) => p.total_qty),
            backgroundColor: ['#10b981', '#6366f1', '#f59e0b', '#0ea5e9', '#ec4899'],
            borderWidth: 2,
            borderColor: '#ffffff',
        },
    ],
}));

const doughnutOptions = {
    responsive: true,
    maintainAspectRatio: false,
    cutout: '62%',
    plugins: {
        legend: {
            position: 'bottom',
            labels: { boxWidth: 10, usePointStyle: true, padding: 14, font: { size: 11 } },
        },
    },
};
</script>

<template>
    <Head title="Dashboard" />

    <AuthenticatedLayout>
        <div class="space-y-6">
            <!-- Hero Header -->
            <div class="relative overflow-hidden rounded-3xl bg-gradient-to-r from-slate-900 via-slate-800 to-emerald-900 p-6 sm:p-8 text-white shadow-lg">
                <div class="relative z-10 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
                    <div>
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 text-emerald-300 text-xs font-medium mb-3">
                            <Clock class="w-3.5 h-3.5" />
                            <span>{{ todayLabel }}</span>
                        </div>
                        <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
                            Selamat Datang, {{ user?.name }}
                        </h1>
                        <p class="mt-1.5 text-sm text-slate-300 max-w-xl">
                            Pantau omzet penjualan, stok sembako menipis, dan performa Toko Firman secara real-time.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-3">
                        <Link
                            :href="route('products.index')"
                            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-sm font-semibold backdrop-blur-sm transition"
                        >
                            <Plus class="w-4 h-4" />
                            <span>Kelola Produk</span>
                        </Link>
                        <Link
                            :href="route('pos.index')"
                            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-sm font-bold shadow-lg shadow-emerald-500/25 transition"
                        >
                            <span>Buka Kasir (POS)</span>
                            <ArrowRight class="w-4 h-4" />
                        </Link>
                    </div>
                </div>
            </div>

            <!-- KPI Cards -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm hover:shadow-md transition">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Omzet Hari Ini</span>
                        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-600 text-white flex items-center justify-center shadow-sm">
                            <Wallet class="w-5 h-5" />
                        </div>
                    </div>
                    <div class="mt-3 text-2xl font-extrabold text-slate-900">
                        {{ formatRupiah(kpis.today_revenue) }}
                    </div>
                    <p class="mt-1.5 text-xs text-slate-500 flex items-center gap-1">
                        <TrendingUp class="w-3.5 h-3.5 text-emerald-500" />
                        <span>Rata-rata: {{ formatRupiah(kpis.avg_transaction) }}</span>
                    </p>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm hover:shadow-md transition">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Transaksi Hari Ini</span>
                        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-500 to-violet-600 text-white flex items-center justify-center shadow-sm">
                            <Receipt class="w-5 h-5" />
                        </div>
                    </div>
                    <div class="mt-3 text-2xl font-extrabold text-slate-900">
                        {{ kpis.today_transactions }} <span class="text-sm font-medium text-slate-400">nota</span>
                    </div>
                    <p class="mt-1.5 text-xs text-slate-500">Tercatat hari ini di kasir</p>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm hover:shadow-md transition">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Katalog Produk</span>
                        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-500 to-blue-600 text-white flex items-center justify-center shadow-sm">
                            <Package class="w-5 h-5" />
                        </div>
                    </div>
                    <div class="mt-3 text-2xl font-extrabold text-slate-900">
                        {{ kpis.total_products }} <span class="text-sm font-medium text-slate-400">item</span>
                    </div>
                    <p class="mt-1.5 text-xs text-slate-500">Produk sembako aktif dijual</p>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm hover:shadow-md transition">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Stok Menipis</span>
                        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-amber-500 to-orange-600 text-white flex items-center justify-center shadow-sm">
                            <AlertTriangle class="w-5 h-5" />
                        </div>
                    </div>
                    <div class="mt-3 text-2xl font-extrabold" :class="kpis.low_stock_count > 0 ? 'text-amber-600' : 'text-slate-900'">
                        {{ kpis.low_stock_count }} <span class="text-sm font-medium text-slate-400">produk</span>
                    </div>
                    <p class="mt-1.5 text-xs text-slate-500">Perlu segera restock supplier</p>
                </div>
            </div>

            <!-- Charts Row -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200/80 p-6 shadow-sm">
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-5">
                        <div>
                            <h2 class="font-bold text-lg text-slate-900">Tren Omzet Penjualan</h2>
                            <p class="text-xs text-slate-500">
                                Total periode: <span class="font-semibold text-emerald-600">{{ formatRupiah(chart.summary?.total_revenue) }}</span>
                                ({{ chart.summary?.total_transactions }} transaksi)
                            </p>
                        </div>
                        <div class="inline-flex rounded-xl bg-slate-100 p-1 text-xs font-semibold">
                            <button
                                @click="switchPeriod('weekly')"
                                :class="period === 'weekly' ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-600 hover:text-slate-900'"
                                class="px-3.5 py-1.5 rounded-lg transition"
                            >
                                7 Hari
                            </button>
                            <button
                                @click="switchPeriod('monthly')"
                                :class="period === 'monthly' ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-600 hover:text-slate-900'"
                                class="px-3.5 py-1.5 rounded-lg transition"
                            >
                                Bulanan
                            </button>
                            <button
                                @click="switchPeriod('yearly')"
                                :class="period === 'yearly' ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-600 hover:text-slate-900'"
                                class="px-3.5 py-1.5 rounded-lg transition"
                            >
                                Tahunan
                            </button>
                        </div>
                    </div>
                    <div class="h-72">
                        <Bar :data="barChartData" :options="barChartOptions" />
                    </div>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200/80 p-6 shadow-sm flex flex-col">
                    <h2 class="font-bold text-lg text-slate-900 mb-1">5 Produk Terlaris</h2>
                    <p class="text-xs text-slate-500 mb-4">Proporsi unit sembako terjual</p>
                    <div v-if="topProducts.length > 0" class="flex-1 min-h-[240px]">
                        <Doughnut :data="doughnutData" :options="doughnutOptions" />
                    </div>
                    <div v-else class="flex-1 flex items-center justify-center text-sm text-slate-400">
                        Belum ada data penjualan.
                    </div>
                </div>
            </div>

            <!-- Bottom Row -->
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <div class="bg-white rounded-2xl border border-slate-200/80 p-6 shadow-sm">
                    <div class="flex items-center justify-between mb-4">
                        <div>
                            <h2 class="font-bold text-lg text-slate-900">Peringatan Stok Menipis</h2>
                            <p class="text-xs text-slate-500">Barang dengan stok ≤ batas minimum</p>
                        </div>
                        <Link
                            :href="route('products.index', { low_stock: 1 })"
                            class="text-xs font-semibold text-emerald-600 hover:text-emerald-700 bg-emerald-50 px-3 py-1.5 rounded-lg"
                        >
                            Kelola Stok →
                        </Link>
                    </div>
                    <div v-if="lowStockProducts.length > 0" class="space-y-3">
                        <div
                            v-for="item in lowStockProducts"
                            :key="item.id"
                            class="p-3 rounded-xl border border-slate-100 bg-slate-50/70 flex items-center justify-between gap-3"
                        >
                            <div class="flex items-center gap-3 min-w-0">
                                <img
                                    :src="item.image || '/images/products/default.svg'"
                                    @error="fallbackImg"
                                    :alt="item.name"
                                    class="w-12 h-12 rounded-xl object-cover bg-white border border-slate-200 shrink-0"
                                />
                                <div class="min-w-0">
                                    <div class="font-semibold text-sm text-slate-800 truncate">{{ item.name }}</div>
                                    <div class="text-xs text-slate-500">{{ item.category?.name }} • Min: {{ item.min_stock }} {{ item.unit }}</div>
                                    <div class="mt-1.5 w-32 h-1.5 bg-slate-200 rounded-full overflow-hidden">
                                        <div
                                            class="h-full rounded-full"
                                            :class="item.stock === 0 ? 'bg-red-500' : 'bg-amber-500'"
                                            :style="{ width: Math.min(100, Math.round((item.stock / Math.max(1, item.min_stock)) * 100)) + '%' }"
                                        ></div>
                                    </div>
                                </div>
                            </div>
                            <span
                                :class="item.stock === 0 ? 'bg-red-100 text-red-700' : 'bg-amber-100 text-amber-700'"
                                class="px-2.5 py-1 rounded-full text-xs font-bold shrink-0"
                            >
                                Sisa {{ item.stock }} {{ item.unit }}
                            </span>
                        </div>
                    </div>
                    <p v-else class="text-sm text-slate-400 py-8 text-center">Semua stok produk aman.</p>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200/80 p-6 shadow-sm">
                    <div class="flex items-center justify-between mb-4">
                        <div>
                            <h2 class="font-bold text-lg text-slate-900">Transaksi Terbaru</h2>
                            <p class="text-xs text-slate-500">5 nota penjualan terakhir</p>
                        </div>
                        <Link
                            :href="route('transactions.index')"
                            class="text-xs font-semibold text-emerald-600 hover:text-emerald-700 bg-emerald-50 px-3 py-1.5 rounded-lg"
                        >
                            Semua Riwayat →
                        </Link>
                    </div>
                    <div v-if="recentTransactions.length > 0" class="divide-y divide-slate-100">
                        <Link
                            v-for="tx in recentTransactions"
                            :key="tx.id"
                            :href="route('transactions.show', tx.id)"
                            class="py-3.5 flex items-center justify-between hover:bg-slate-50 -mx-2 px-3 rounded-xl transition"
                        >
                            <div>
                                <div class="font-bold text-sm text-slate-800">{{ tx.invoice_number }}</div>
                                <div class="text-xs text-slate-500 mt-0.5 flex items-center gap-2">
                                    <span>{{ tx.customer_name || 'Pelanggan Umum' }}</span>
                                    <span class="px-1.5 py-0.5 rounded text-[10px] font-bold uppercase" :class="tx.payment_method === 'qris' ? 'bg-indigo-50 text-indigo-700' : 'bg-emerald-50 text-emerald-700'">
                                        {{ tx.payment_method }}
                                    </span>
                                </div>
                            </div>
                            <div class="text-right">
                                <div class="font-bold text-sm text-emerald-600">{{ formatRupiah(tx.total_amount) }}</div>
                                <div class="text-xs text-slate-400">{{ tx.user?.name }}</div>
                            </div>
                        </Link>
                    </div>
                    <p v-else class="text-sm text-slate-400 py-8 text-center">Belum ada transaksi.</p>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
