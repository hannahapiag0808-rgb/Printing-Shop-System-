# Printing-Shop-System-
An ERP System for Printing Shop Business 
import React, { useState, useEffect } from 'react';
import { 
  LineChart, Line, BarChart, Bar, PieChart, Pie, Cell, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, Legend 
} from 'recharts';
import { 
  LayoutDashboard, Package, ShoppingCart, Users, FileText, LogOut, 
  Plus, Search, AlertTriangle, CheckCircle, User, Printer, Download
} from 'lucide-react';

// --- INITIAL DATA & CATALOG ---
const INITIAL_INVENTORY = [
  { id: 1, name: "Short Bond Paper (Print)", category: "Document", price: 5, stock: 5000 },
  { id: 2, name: "Long Bond Paper (Print)", category: "Document", price: 7, stock: 4500 },
  { id: 3, name: "Thesis Printing & Binding", category: "Academic", price: 350, stock: 100 },
  { id: 4, name: "Customized Mug", category: "Personalized", price: 150, stock: 45 },
  { id: 5, name: "Customized T-Shirt", category: "Personalized", price: 250, stock: 30 },
  { id: 6, name: "Business Cards (100pcs)", category: "Marketing", price: 450, stock: 20 },
  { id: 7, name: "Tarpaulin Printing (per sq ft)", category: "Marketing", price: 25, stock: 1000 },
  { id: 8, name: "Lamination (A4)", category: "Services", price: 40, stock: 200 },
  { id: 9, name: "ID Lace Printing", category: "Personalized", price: 80, stock: 150 },
  { id: 10, name: "Wedding Souvenirs", category: "Events", price: 55, stock: 500 },
  { id: 11, name: "Flyers (A5)", category: "Marketing", price: 3, stock: 2000 },
  { id: 12, name: "Passport ID Photo", category: "Services", price: 60, stock: 100 }
];

const COLORS = ['#0088FE', '#00C49F', '#FFBB28', '#FF8042', '#8884d8'];

const App = () => {
  const [user, setUser] = useState(null); // { name: 'Admin', role: 'Admin' }
  const [view, setView] = useState('dashboard');
  const [inventory, setInventory] = useState(INITIAL_INVENTORY);
  const [sales, setSales] = useState([]);
  const [customers, setCustomers] = useState([]);
  const [cart, setCart] = useState([]);

  // --- MOCK DATA GENERATOR (10-15 Customers/Day) ---
  const generateDailySales = () => {
    const names = ["James Smith", "Maria Garcia", "Robert Chen", "Sarah Miller", "Kevin Wilson", "Linda Taylor", "David Lee", "Elena Rodriguez", "John Doe", "Jane Smith", "Alex Wong", "Chris Evans", "Patty May", "Tom Harris", "Susan Bone"];
    const count = Math.floor(Math.random() * (15 - 10 + 1)) + 10;
    const newSales = [];
    const newCustomers = [...customers];

    for (let i = 0; i < count; i++) {
      const productCount = Math.floor(Math.random() * 5) + 1;
      const selectedItems = [];
      let total = 0;

      for (let j = 0; j < productCount; j++) {
        const product = inventory[Math.floor(Math.random() * inventory.length)];
        const qty = Math.floor(Math.random() * 3) + 1;
        selectedItems.push({ ...product, quantity: qty });
        total += product.price * qty;
        
        // Update Inventory
        setInventory(prev => prev.map(inv => 
          inv.id === product.id ? { ...inv, stock: inv.stock - qty } : inv
        ));
      }

      const sale = {
        id: `INV-${Math.random().toString(36).substr(2, 9).toUpperCase()}`,
        customer: names[i] || `Customer ${i}`,
        items: selectedItems,
        total,
        date: new Date().toLocaleDateString(),
        timestamp: new Date()
      };
      newSales.push(sale);
      
      if (!newCustomers.find(c => c.name === sale.customer)) {
        newCustomers.push({ name: sale.customer, email: `${sale.customer.replace(' ', '.').toLowerCase()}@example.com`, points: 10 });
      }
    }
    setSales([...sales, ...newSales]);
    setCustomers(newCustomers);
    alert(`Generated ${count} simulated transactions for today!`);
  };

  // --- LOGIN COMPONENT ---
  if (!user) {
    return (
      <div className="min-h-screen bg-slate-100 flex items-center justify-center p-4">
        <div className="bg-white p-8 rounded-xl shadow-lg w-full max-w-md">
          <h1 className="text-2xl font-bold text-center mb-6 text-indigo-600">PrintPro ERP Login</h1>
          <div className="space-y-4">
            <button onClick={() => setUser({name: 'Admin User', role: 'Admin'})} className="w-full bg-indigo-600 text-white py-2 rounded hover:bg-indigo-700 transition">Login as Admin</button>
            <button onClick={() => setUser({name: 'Staff Member', role: 'Staff'})} className="w-full bg-slate-600 text-white py-2 rounded hover:bg-slate-700 transition">Login as Staff</button>
          </div>
        </div>
      </div>
    );
  }

  return (
    <div className="flex h-screen bg-slate-50 overflow-hidden font-sans">
      {/* Sidebar */}
      <aside className="w-64 bg-slate-900 text-white flex flex-col">
        <div className="p-6 text-xl font-bold border-b border-slate-800">PrintPro ERP</div>
        <nav className="flex-1 p-4 space-y-2">
          <NavItem icon={<LayoutDashboard size={20}/>} label="Dashboard" active={view === 'dashboard'} onClick={() => setView('dashboard')} />
          <NavItem icon={<ShoppingCart size={20}/>} label="Sales / POS" active={view === 'pos'} onClick={() => setView('pos')} />
          <NavItem icon={<Package size={20}/>} label="Inventory" active={view === 'inventory'} onClick={() => setView('inventory')} />
          <NavItem icon={<Users size={20}/>} label="Customers" active={view === 'customers'} onClick={() => setView('customers')} />
          <NavItem icon={<FileText size={20}/>} label="Reports" active={view === 'reports'} onClick={() => setView('reports')} />
        </nav>
        <div className="p-4 border-t border-slate-800">
          <div className="flex items-center gap-3 mb-4 p-2 bg-slate-800 rounded">
            <User size={32} className="bg-slate-600 rounded-full p-1" />
            <div className="text-sm">
              <p className="font-medium">{user.name}</p>
              <p className="text-slate-400 text-xs">{user.role}</p>
            </div>
          </div>
          <button onClick={() => setUser(null)} className="flex items-center gap-2 text-slate-400 hover:text-white transition w-full">
            <LogOut size={18}/> Logout
          </button>
        </div>
      </aside>

      {/* Main Content */}
      <main className="flex-1 overflow-y-auto p-8">
        {view === 'dashboard' && <Dashboard sales={sales} inventory={inventory} />}
        {view === 'pos' && <POS inventory={inventory} setInventory={setInventory} sales={sales} setSales={setSales} generateDailySales={generateDailySales} />}
        {view === 'inventory' && <Inventory inventory={inventory} />}
        {view === 'customers' && <CustomerList customers={customers} sales={sales} />}
        {view === 'reports' && <Reports sales={sales} />}
      </main>
    </div>
  );
};

// --- SUB-COMPONENTS ---

const NavItem = ({ icon, label, active, onClick }) => (
  <button 
    onClick={onClick}
    className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg transition ${active ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:bg-slate-800 hover:text-white'}`}
  >
    {icon} <span>{label}</span>
  </button>
);

const Dashboard = ({ sales, inventory }) => {
  const dailyTotal = sales.reduce((acc, sale) => acc + sale.total, 0);
  const lowStockCount = inventory.filter(i => i.stock < 50).length;
  
  const categoryData = [
    { name: 'Document', value: 400 },
    { name: 'Personalized', value: 300 },
    { name: 'Marketing', value: 300 },
    { name: 'Events', value: 200 },
  ];

  const salesData = [
    { name: 'Mon', sales: 4000 },
    { name: 'Tue', sales: 3000 },
    { name: 'Wed', sales: 2000 },
    { name: 'Thu', sales: 2780 },
    { name: 'Fri', sales: 1890 },
    { name: 'Sat', sales: 2390 },
    { name: 'Sun', sales: 3490 },
  ];

  return (
    <div className="space-y-6">
      <h2 className="text-2xl font-bold text-slate-800">Business Overview</h2>
      
      {/* KPIs */}
      <div className="grid grid-cols-1 md:grid-cols-4 gap-6">
        <KPICard title="Daily Sales" value={`₱${dailyTotal.toLocaleString()}`} icon={<ShoppingCart className="text-blue-600"/>} trend="+12%" />
        <KPICard title="Monthly Revenue" value="₱142,500" icon={<FileText className="text-green-600"/>} trend="+5%" />
        <KPICard title="Active Orders" value={sales.length} icon={<Printer className="text-purple-600"/>} trend="Normal" />
        <KPICard title="Low Stock Alerts" value={lowStockCount} icon={<AlertTriangle className="text-red-600"/>} color="bg-red-50" />
      </div>

      {/* Charts */}
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
          <h3 className="font-semibold mb-4">Weekly Sales Performance</h3>
          <div className="h-64">
            <ResponsiveContainer width="100%" height="100%">
              <BarChart data={salesData}>
                <CartesianGrid strokeDasharray="3 3" vertical={false} />
                <XAxis dataKey="name" />
                <YAxis />
                <Tooltip />
                <Bar dataKey="sales" fill="#4f46e5" radius={[4, 4, 0, 0]} />
              </BarChart>
            </ResponsiveContainer>
          </div>
        </div>

        <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
          <h3 className="font-semibold mb-4">Revenue by Category</h3>
          <div className="h-64">
            <ResponsiveContainer width="100%" height="100%">
              <PieChart>
                <Pie data={categoryData} innerRadius={60} outerRadius={80} paddingAngle={5} dataKey="value">
                  {categoryData.map((entry, index) => <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />)}
                </Pie>
                <Tooltip />
                <Legend />
              </PieChart>
            </ResponsiveContainer>
          </div>
        </div>
      </div>

      {/* Inventory Table Summary */}
      <div className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
        <div className="p-6 border-b border-slate-200 flex justify-between items-center">
          <h3 className="font-semibold">Stock Status Overview</h3>
        </div>
        <table className="w-full text-left">
          <thead className="bg-slate-50 text-slate-500 text-sm uppercase">
            <tr>
              <th className="px-6 py-3">Product Name</th>
              <th className="px-6 py-3">Category</th>
              <th className="px-6 py-3">Stock Level</th>
              <th className="px-6 py-3">Status</th>
            </tr>
          </thead>
          <tbody className="divide-y divide-slate-100">
            {inventory.slice(0, 5).map(item => (
              <tr key={item.id} className="hover:bg-slate-50 transition">
                <td className="px-6 py-4 font-medium">{item.name}</td>
                <td className="px-6 py-4 text-slate-600">{item.category}</td>
                <td className="px-6 py-4">{item.stock}</td>
                <td className="px-6 py-4">
                  {item.stock > 100 ? 
                    <span className="px-2 py-1 bg-green-100 text-green-700 rounded-full text-xs font-medium">In Stock</span> :
                    <span className="px-2 py-1 bg-red-100 text-red-700 rounded-full text-xs font-medium">Low Stock</span>
                  }
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
};

const KPICard = ({ title, value, icon, trend, color = "bg-white" }) => (
  <div className={`${color} p-6 rounded-xl shadow-sm border border-slate-200`}>
    <div className="flex justify-between items-start mb-4">
      <div className="p-2 bg-slate-50 rounded-lg">{icon}</div>
      {trend && <span className="text-xs font-semibold text-green-600 bg-green-50 px-2 py-1 rounded">{trend}</span>}
    </div>
    <p className="text-slate-500 text-sm font-medium">{title}</p>
    <h4 className="text-2xl font-bold mt-1">{value}</h4>
  </div>
);

const POS = ({ inventory, setInventory, sales, setSales, generateDailySales }) => {
  const [cart, setCart] = useState([]);
  const [search, setSearch] = useState("");

  const addToCart = (product) => {
    const existing = cart.find(c => c.id === product.id);
    if (existing) {
      setCart(cart.map(c => c.id === product.id ? { ...c, quantity: c.quantity + 1 } : c));
    } else {
      setCart([...cart, { ...product, quantity: 1 }]);
    }
  };

  const completeSale = () => {
    if (cart.length === 0) return;
    const total = cart.reduce((acc, item) => acc + (item.price * item.quantity), 0);
    const newSale = {
      id: `INV-${Date.now()}`,
      customer: "Walk-in Customer",
      items: [...cart],
      total,
      date: new Date().toLocaleDateString()
    };
    
    // Update Inventory
    const newInv = [...inventory];
    cart.forEach(item => {
      const idx = newInv.findIndex(i => i.id === item.id);
      newInv[idx].stock -= item.quantity;
    });
    
    setInventory(newInv);
    setSales([...sales, newSale]);
    setCart([]);
    alert("Transaction Successful! Receipt Generated.");
  };

  return (
    <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <div className="lg:col-span-2 space-y-6">
        <div className="flex justify-between items-center">
          <h2 className="text-2xl font-bold">Point of Sale</h2>
          <button 
            onClick={generateDailySales}
            className="bg-purple-600 text-white px-4 py-2 rounded-lg flex items-center gap-2 hover:bg-purple-700"
          >
            <Download size={18}/> Generate 10-15 Random Sales
          </button>
        </div>
        
        <div className="relative">
          <Search className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" size={20} />
          <input 
            type="text" 
            placeholder="Search products (e.g. Mug, Tarpaulin, ID...)" 
            className="w-full pl-10 pr-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-indigo-500 outline-none"
            onChange={(e) => setSearch(e.target.value)}
          />
        </div>

        <div className="grid grid-cols-2 md:grid-cols-3 gap-4">
          {inventory
            .filter(item => item.name.toLowerCase().includes(search.toLowerCase()))
            .map(item => (
            <div 
              key={item.id} 
              onClick={() => addToCart(item)}
              className="bg-white p-4 rounded-xl border border-slate-200 cursor-pointer hover:border-indigo-500 hover:shadow-md transition"
            >
              <div className="text-xs font-semibold text-indigo-600 uppercase mb-1">{item.category}</div>
              <h5 className="font-bold text-slate-800 h-10 overflow-hidden">{item.name}</h5>
              <div className="flex justify-between items-center mt-4">
                <span className="font-bold text-lg">₱{item.price}</span>
                <span className={`text-xs ${item.stock < 50 ? 'text-red-500' : 'text-slate-400'}`}>Stock: {item.stock}</span>
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* Cart sidebar */}
      <div className="bg-white rounded-xl shadow-lg border border-slate-200 flex flex-col h-[calc(100vh-120px)]">
        <div className="p-6 border-b border-slate-100">
          <h3 className="text-lg font-bold flex items-center gap-2">
            <ShoppingCart size={20}/> Current Order
          </h3>
        </div>
        <div className="flex-1 overflow-y-auto p-6 space-y-4">
          {cart.map(item => (
            <div key={item.id} className="flex justify-between items-center text-sm">
              <div>
                <p className="font-medium">{item.name}</p>
                <p className="text-slate-400">{item.quantity} x ₱{item.price}</p>
              </div>
              <p className="font-bold">₱{item.price * item.quantity}</p>
            </div>
          ))}
          {cart.length === 0 && (
            <div className="text-center py-10 text-slate-400">Cart is empty</div>
          )}
        </div>
        <div className="p-6 bg-slate-50 border-t border-slate-100 space-y-4">
          <div className="flex justify-between text-lg font-bold">
            <span>Total</span>
            <span>₱{cart.reduce((acc, i) => acc + (i.price * i.quantity), 0)}</span>
          </div>
          <button 
            disabled={cart.length === 0}
            onClick={completeSale}
            className="w-full bg-indigo-600 text-white py-3 rounded-xl font-bold hover:bg-indigo-700 transition disabled:opacity-50"
          >
            Complete Transaction
          </button>
        </div>
      </div>
    </div>
  );
};

const Inventory = ({ inventory }) => (
  <div className="space-y-6">
    <div className="flex justify-between items-center">
      <h2 className="text-2xl font-bold">Inventory Management</h2>
      <button className="bg-indigo-600 text-white px-4 py-2 rounded-lg flex items-center gap-2">
        <Plus size={18}/> Add Product
      </button>
    </div>
    <div className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
      <table className="w-full text-left">
        <thead className="bg-slate-50 text-slate-500 text-sm uppercase">
          <tr>
            <th className="px-6 py-4">ID</th>
            <th className="px-6 py-4">Product Name</th>
            <th className="px-6 py-4">Category</th>
            <th className="px-6 py-4">Unit Price</th>
            <th className="px-6 py-4">Stock Level</th>
            <th className="px-6 py-4">Alert</th>
          </tr>
        </thead>
        <tbody className="divide-y divide-slate-100">
          {inventory.map(item => (
            <tr key={item.id} className="hover:bg-slate-50 transition">
              <td className="px-6 py-4 text-slate-400">#00{item.id}</td>
              <td className="px-6 py-4 font-bold">{item.name}</td>
              <td className="px-6 py-4">
                <span className="px-2 py-1 bg-slate-100 rounded text-xs">{item.category}</span>
              </td>
              <td className="px-6 py-4">₱{item.price.toFixed(2)}</td>
              <td className="px-6 py-4">{item.stock.toLocaleString()}</td>
              <td className="px-6 py-4">
                {item.stock < 50 ? (
                  <div className="flex items-center gap-1 text-red-600 font-medium text-sm">
                    <AlertTriangle size={16}/> Low Stock
                  </div>
                ) : (
                  <div className="flex items-center gap-1 text-green-600 font-medium text-sm">
                    <CheckCircle size={16}/> Optimal
                  </div>
                )}
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  </div>
);

const CustomerList = ({ customers, sales }) => (
  <div className="space-y-6">
    <h2 className="text-2xl font-bold">Customer Management</h2>
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      {customers.map((customer, idx) => {
        const history = sales.filter(s => s.customer === customer.name);
        return (
          <div key={idx} className="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
            <div className="flex items-center gap-4 mb-4">
              <div className="w-12 h-12 bg-indigo-100 text-indigo-700 rounded-full flex items-center justify-center font-bold text-xl">
                {customer.name.charAt(0)}
              </div>
              <div>
                <h4 className="font-bold">{customer.name}</h4>
                <p className="text-xs text-slate-400">{customer.email}</p>
              </div>
            </div>
            <div className="grid grid-cols-2 gap-4 text-center text-sm border-t pt-4">
              <div>
                <p className="text-slate-500">Orders</p>
                <p className="font-bold text-lg">{history.length}</p>
              </div>
              <div>
                <p className="text-slate-500">Total Spent</p>
                <p className="font-bold text-lg text-green-600">₱{history.reduce((a, b) => a + b.total, 0)}</p>
              </div>
            </div>
          </div>
        );
      })}
    </div>
  </div>
);

const Reports = ({ sales }) => (
  <div className="space-y-6">
    <div className="flex justify-between items-center">
      <h2 className="text-2xl font-bold">Performance Reports</h2>
      <div className="flex gap-2">
        <button className="bg-white border border-slate-200 px-4 py-2 rounded-lg text-sm">Daily</button>
        <button className="bg-indigo-600 text-white px-4 py-2 rounded-lg text-sm">Monthly</button>
      </div>
    </div>
    
    <div className="bg-white p-6 rounded-xl border border-slate-200">
      <h3 className="font-bold mb-6">Recent Transactions</h3>
      <table className="w-full text-left">
        <thead className="bg-slate-50 text-slate-500 text-sm">
          <tr>
            <th className="px-6 py-3">Invoice ID</th>
            <th className="px-6 py-3">Date</th>
            <th className="px-6 py-3">Customer</th>
            <th className="px-6 py-3">Items</th>
            <th className="px-6 py-3 text-right">Total Amount</th>
          </tr>
        </thead>
        <tbody className="divide-y divide-slate-100">
          {sales.slice().reverse().map(sale => (
            <tr key={sale.id} className="hover:bg-slate-50 transition text-sm">
              <td className="px-6 py-4 font-mono text-indigo-600">{sale.id}</td>
              <td className="px-6 py-4">{sale.date}</td>
              <td className="px-6 py-4 font-medium">{sale.customer}</td>
              <td className="px-6 py-4">{sale.items.length} Product(s)</td>
              <td className="px-6 py-4 text-right font-bold text-slate-900">₱{sale.total.toLocaleString()}</td>
            </tr>
          ))}
          {sales.length === 0 && (
            <tr>
              <td colSpan="5" className="text-center py-10 text-slate-400">No data available. Go to POS to generate sales.</td>
            </tr>
          )}
        </tbody>
      </table>
    </div>
  </div>
);

export default App;
